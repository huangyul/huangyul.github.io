# BFS（广度优先搜索）
## 核心考点

- **核心算法与子模型**：网格单源最短路、**多源 BFS**（同时扩散）、连通块染色计数、带状态扩展的 BFS（多维 `visited`）。
    
- **时空复杂度特征**：时间复杂度 $O(M \times N)$，每个合法状态最多入队一次、出队一次，天然保证无权图（等代价移动）下的首次到达即最短路径。
    
- **关键编码技巧**：队列按层快照锁定（`size := len(queue)`）与**入队瞬间即标记 `visited`**（防止同层节点重复拉取同一个邻居）。
    

## 核心直觉与模型

直接深度递归搜索容易在无权图中绕远路且难以控制步数，通过**队列按层推进**可将求“最少步数/最小扩散时间”转化为逐圈向外扩张的物理传播过程。

- **水波纹扩散（FIFO 队列）**：以初始源点为圆心，每次将当前圈所有节点出队，并把它们四周未访问的合法邻居统一压入队尾，形成严格递增的同心圆层级。
    
- **并发对齐不变量（多源同步）**：
    
    - **目标状态**：多个初始源头（如多个病毒源、多个基站）同时开始传播，求覆盖全图的最少时间。
        
    - **终止与推进边界**：开局将所有初始源头一次性压入队列作为第 `0` 层；每处理完当前层的 `size` 个节点，扩散时间 `steps++`；当队列为空或目标计数器归零时终止。
        
- **防重锁机制（入队即标记）**：必须在邻居**入队瞬间**立刻置 `visited[nr][nc] = true`（或原地修改 `grid` 状态），绝不能等到节点出队时再标记，从而消除同层相邻节点重复将同一个公共邻居塞入队列导致的内存爆炸。
    

## 算法步骤

1. **初始化数据结构**：定义四方向偏移数组 `dirs := [4][2]int{{-1, 0}, {1, 0}, {0, -1}, {0, 1}}`，初始化切片队列 `queue := [][2]int{}`、访问矩阵 `visited`（或直接复用原数组）以及目标计数器（如 `fresh`）。
    
2. **装填初始层（第 0 层）**：遍历网格，单源问题将唯一起点入队，多源问题将所有初始源点全部入队，并同步标记为已访问。
    
3. **按层循环推进**：当 `len(queue) > 0`（且目标未达成）时进入外层循环；先记录当前层节点数 `size := len(queue)`，必要时步数 `steps++`。
    
4. **内层出队与四周扩散**：循环 `size` 次弹出队首 `curr := queue[0]; queue = queue[1:]`；枚举 4 个方向计算新坐标 `(nr, nc)`，校验不越界、未访问且非障碍物后，立即标记已访问并追加到 `queue` 尾部。
    
5. **收尾与边界校验**：退出循环后，检查是否成功抵达终点或目标计数器是否已归零（如 `fresh > 0` 说明存在无法触及的孤岛，返回 `-1`），否则返回累计步数 `steps`。
    

## Go 标杆代码



```go
// 以经典多源 BFS（LeetCode 994. 腐烂的橘子 / OD 信号扩散）为标准范式
func bfsMultiSource(grid [][]int) int {
	m, n := len(grid), len(grid[0])
	queue := [][2]int{}
	fresh := 0 // 待扩散目标总数

	// 1. 装填第 0 层：统计目标总数，并将所有初始源点一次性入队
	for r := 0; r < m; r++ {
		for c := 0; c < n; c++ {
			if grid[r][c] == 2 {
				queue = append(queue, [2]int{r, c})
			} else if grid[r][c] == 1 {
				fresh++
			}
		}
	}

	// 边界特判：开局无待扩散目标，耗时为 0
	if fresh == 0 {
		return 0
	}

	dirs := [4][2]int{{-1, 0}, {1, 0}, {0, -1}, {0, 1}}
	steps := 0

	// 2. 按层水波纹推进（增加 fresh > 0 条件可避免最后一圈空转多加 1 步）
	for len(queue) > 0 && fresh > 0 {
		steps++
		size := len(queue) // 锁定当前层宽度
		for i := 0; i < size; i++ {
			curr := queue[0]
			queue = queue[1:]

			// 3. 向四周合法邻居扩散
			for _, d := range dirs {
				nr, nc := curr[0]+d[0], curr[1]+d[1]
				if nr >= 0 && nr < m && nc >= 0 && nc < n && grid[nr][nc] == 1 {
					grid[nr][nc] = 2 // 入队瞬间原地标记已访问，防止重复入队
					fresh--
					queue = append(queue, [2]int{nr, nc})
				}
			}
		}
	}

	// 4. 收尾校验：若仍有未触及的目标则返回 -1
	if fresh > 0 {
		return -1
	}
	return steps
}
```

## 复杂度分析

- **时间复杂度**：$O(M \times N)$，其中 $M$、$N$ 为网格行数与列数，每个单元格最多入队和出队各一次。
    
- **空间复杂度**：$O(M \times N)$，最坏情况下队列中同时存储一层及下一层节点，占用空间与网格面积呈线性正比。
    

## 易错点与边界避坑

- **步数多算 1 步的经典 Bug**：当最后一批节点扩散完成后，它们依然在队列中，下一轮外层循环还会再出队一次。解决办法有两种：要么在 `for` 条件中加上 `&& fresh > 0`，要么在内层 `for` 结束后判断 `if len(queue) > 0 { steps++ }`。
    
- **出队才标记导致 MLE/TLE**：如果把 `visited[nr][nc] = true` 写在出队之后，同一层的两个节点会把共同邻居重复入队，导致队列指数级膨胀超时。
    
- **起点即终点 / 开局无目标**：在进入 `for` 循环前务必先判断开局是否已经满足结束条件（如 `fresh == 0` 或起点等于终点），直接返回 `0`。
    

## 华为 OD 考场关联与变体

- **200 分压轴高频外壳**：通常包装为“病毒感染、服务器广播、基站信号覆盖、荒岛求生/迷宫逃脱”。在 ACM 模式下读取大网格时，务必配置 `scanner.Buffer(make([]byte, 1024*1024), 1024*1024)` 防止单行超长截断。
    
- **同模具核心母题**：**LeetCode 200（岛屿数量）**（连通块染色）、**LeetCode 994（腐烂的橘子）**（正向多源扩散）、**LeetCode 542（01 矩阵）**（将所有 `0` 作为起点逆向扩散求最近距离）、**LeetCode 1293（网格中的最短路径）**（状态升维为 `[3]int{r, c, restK}`，配合三维 `visited[m][n][k+1]bool`）。


## 广度优先遍历（BFS）四大核心子模型

#### 1. 连通块染色计数（Connected Components）

- **标杆题：LeetCode 200. 岛屿数量**（中等）
    
- **考察机制**：网格遍历 + 原地染色。常用于统计独立区域数量、计算最大岛屿面积或区域合并场景。
    
- **解题思路**：
    
    1. **外层扫描触发**：双重循环遍历网格，每当遇到未访问的陆地 `'1'`，说明发现了一座新岛屿，结果 `count++`，并立即以此为起点启动 BFS。
        
    2. **入队即淹没（防重核心）**：起点入队瞬间将其原地修改为 `'0'`（充当 `visited` 标记），向四周扩散时，只要合法邻居也是 `'1'`，同样在入队瞬间置为 `'0'`。
        
    3. **终止条件**：队列清空代表整座连通岛屿已被完全“淹没”，回到外层循环继续寻找下一座岛屿。
        
    4. **复杂度**：时间 $O(M \times N)$，每个格子最多入队一次；空间 $O(\min(M, N))$，最坏情况下队列同时存储对角线长度的节点。
        
- **Go 极简核心**：
    


```go
func numIslands(grid [][]byte) int {
	m, n := len(grid), len(grid[0])
	dirs := [4][2]int{{-1, 0}, {1, 0}, {0, -1}, {0, 1}}
	count := 0

	for r := 0; r < m; r++ {
		for c := 0; c < n; c++ {
			if grid[r][c] == '1' {
				count++
				grid[r][c] = '0' // 起点入队即淹没
				queue := [][2]int{{r, c}}
				for len(queue) > 0 {
					curr := queue[0]
					queue = queue[1:]
					for _, d := range dirs {
						nr, nc := curr[0]+d[0], curr[1]+d[1]
						if nr >= 0 && nr < m && nc >= 0 && nc < n && grid[nr][nc] == '1' {
							grid[nr][nc] = '0' // 邻居入队即淹没
							queue = append(queue, [2]int{nr, nc})
						}
					}
				}
			}
		}
	}
	return count
}
```

#### 2. 正向多源扩散（Forward Multi-Source BFS）

- **标杆题：LeetCode 994. 腐烂的橘子**（中等）
    
- **考察机制**：多起点同步按层推进。常用于模拟病毒传播、服务器广播、火灾蔓延等“多点同时向外扩散”的求最少时间问题。
    
- **解题思路**：
    
    1. **装填第 0 层**：开局扫描全图，统计好橘子总数 `fresh`，同时将所有初始腐烂橘子（`2`）一次性压入队列作为第 `0` 层。
        
    2. **按层锁定推进**：当 `len(queue) > 0 && fresh > 0` 时，耗时 `minutes++`；通过 `size := len(queue)` 锁定当前层宽度，确保同一分钟内的感染源齐头并进。
        
    3. **状态更新与终止**：扩散时遇到好橘子（`1`），原地改为 `2` 并执行 `fresh--`；循环结束后若 `fresh > 0` 说明存在无法触及的孤岛，返回 `-1`。
        
    4. **复杂度**：时间 $O(M \times N)$，全图遍历及每个节点最多入队一次；空间 $O(M \times N)$，最坏情况下全图均为初始源点。
        
- **Go 极简核心**：
    


```go
func orangesRotting(grid [][]int) int {
	m, n := len(grid), len(grid[0])
	queue := [][2]int{}
	fresh := 0
	for r := 0; r < m; r++ {
		for c := 0; c < n; c++ {
			if grid[r][c] == 2 {
				queue = append(queue, [2]int{r, c})
			} else if grid[r][c] == 1 {
				fresh++
			}
		}
	}

	dirs := [4][2]int{{-1, 0}, {1, 0}, {0, -1}, {0, 1}}
	minutes := 0
	for len(queue) > 0 && fresh > 0 {
		minutes++
		size := len(queue)
		for i := 0; i < size; i++ {
			curr := queue[0]
			queue = queue[1:]
			for _, d := range dirs {
				nr, nc := curr[0]+d[0], curr[1]+d[1]
				if nr >= 0 && nr < m && nc >= 0 && nc < n && grid[nr][nc] == 1 {
					grid[nr][nc] = 2
					fresh--
					queue = append(queue, [2]int{nr, nc})
				}
			}
		}
	}
	if fresh > 0 {
		return -1
	}
	return minutes
}
```

#### 3. 逆向多源最短路（Reverse Multi-Source BFS）

- **标杆题：LeetCode 542. 01 矩阵**（中等）
    
- **考察机制**：逆向思维 + 多源 BFS。当题目要求“每个起点到最近目标的距离”时，若从每个 `1` 单独出发会超时，必须转为**从所有目标 `0` 同时出发反向扩散**。
    
- **解题思路**：
    
    1. **逆向初始化**：遍历矩阵，把所有 `0` 全部作为第 `0` 层源点入队；把所有 `1` 原地标记为 `-1`（既代表“未访问”，也代表“距离待计算”）。
        
    2. **水波纹首次触达**：从队列取出节点 `(r, c)` 向四周扩散，一旦撞见值为 `-1` 的格子，说明它是首次被最近的 `0` 触达，直接更新距离 `mat[nr][nc] = mat[r][c] + 1`。
        
    3. **终止条件**：更新距离后的格子不再是 `-1`（自动完成 `visited` 标记）并入队继续向外传递距离，直到队列清空。
        
    4. **复杂度**：时间 $O(M \times N)$，避免了对每个 `1` 重复搜索；空间 $O(M \times N)$，用于存储扩散队列。
        
- **Go 极简核心**：
    


```go
func updateMatrix(mat [][]int) [][]int {
	m, n := len(mat), len(mat[0])
	queue := [][2]int{}
	for r := 0; r < m; r++ {
		for c := 0; c < n; c++ {
			if mat[r][c] == 0 {
				queue = append(queue, [2]int{r, c}) // 所有 0 作为初始源点
			} else {
				mat[r][c] = -1 // 标记为未访问
			}
		}
	}

	dirs := [4][2]int{{-1, 0}, {1, 0}, {0, -1}, {0, 1}}
	for len(queue) > 0 {
		curr := queue[0]
		queue = queue[1:]
		r, c := curr[0], curr[1]
		for _, d := range dirs {
			nr, nc := r+d[0], c+d[1]
			if nr >= 0 && nr < m && nc >= 0 && nc < n && mat[nr][nc] == -1 {
				mat[nr][nc] = mat[r][c] + 1 // 首次触达即最短距离
				queue = append(queue, [2]int{nr, nc})
			}
		}
	}
	return mat
}
```

#### 4. 带状态扩展的 BFS（State-Space BFS）

- **标杆题：LeetCode 1293. 网格中的最短路径**（困难）
    
- **考察机制**：二维坐标升维 + 三维 `visited` 判重。当允许有限次“穿墙/消除障碍/使用道具”时，同一格子在不同剩余次数下状态不同，不能只用二维数组判重。
    
- **解题思路**：
    
    1. **定义扩展状态**：队列节点升级为三元组 `[3]int{r, c, restK}`，表示到达 `(r, c)` 时还剩余 `restK` 次消除障碍的机会；判重数组升维为 `visited[m][n][k+1]bool`。
        
    2. **剪枝与特判**：若 `k >= m + n - 3`（曼哈顿距离上的障碍物上限），可直接走直角边界直达，返回 `m + n - 2`。
        
    3. **分情况状态转移**：向四周探索 `(nr, nc)` 时，若为空地（`0`）则保持 `restK` 不变；若为障碍物（`1`）且 `restK > 0`，则消耗一次机会变为 `restK - 1`。只要新状态 `(nr, nc, nextK)` 未访问过，立即标记并入队。
        
    4. **复杂度**：时间 $O(M \times N \times \min(K, M+N))$；空间 $O(M \times N \times \min(K, M+N))$。
        
- **Go 极简核心**：
    


```go
func shortestPath(grid [][]int, k int) int {
	m, n := len(grid), len(grid[0])
	if m == 1 && n == 1 {
		return 0
	}
	if k >= m+n-3 { // 剪枝：消除次数足够打通任意直角路径
		return m + n - 2
	}

	visited := make([][][]bool, m)
	for i := range visited {
		visited[i] = make([][]bool, n)
		for j := range visited[i] {
			visited[i][j] = make([]bool, k+1)
		}
	}

	queue := [][3]int{{0, 0, k}}
	visited[0][0][k] = true
	dirs := [4][2]int{{-1, 0}, {1, 0}, {0, -1}, {0, 1}}
	steps := 0

	for len(queue) > 0 {
		steps++
		size := len(queue)
		for i := 0; i < size; i++ {
			curr := queue[0]
			queue = queue[1:]
			r, c, restK := curr[0], curr[1], curr[2]

			for _, d := range dirs {
				nr, nc := r+d[0], c+d[1]
				if nr < 0 || nr >= m || nc < 0 || nc >= n {
					continue
				}
				if nr == m-1 && nc == n-1 {
					return steps // 首次到达终点即最短步数
				}
				nextK := restK - grid[nr][nc] // 遇到 1 自动扣减 1 次机会
				if nextK >= 0 && !visited[nr][nc][nextK] {
					visited[nr][nc][nextK] = true
					queue = append(queue, [3]int{nr, nc, nextK})
				}
			}
		}
	}
	return -1
}
```