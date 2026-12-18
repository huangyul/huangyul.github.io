
# 1. 核心本质与通俗直觉

**本质：带“后悔药”的穷举搜索（暴力试错 + 撤销现场）。**

想象你在走一个多岔路口的迷宫：

1. 选一条路往前走（**做选择**）；
    
2. 一直走下去看看能不能到终点（**递归**）；
    
3. 发现是死胡同或者已经记录完一条路线，退回上一个路口，擦掉刚才做的记号（**撤销选择**），再换另一条路试。
    

**考场一眼识别信号：**

- **问法特征**：“输出**所有**可能的组合 / 排列 / 方案 / 路径”、“判断**是否存在**某种分割或分配方案”。
    
- **数据范围特征**：输入规模 $N$ 通常非常小（一般 **$N \le 15 \sim 20$**）。看到这个数据范围，基本可以直接反应过来是回溯或 DFS。
    

# 2. 华为 OD 考纲划重点

在华为 OD 中，回溯主要集中在以下 **4 个高频子模型**：

|**子模型**|**分值**|**考场常见外壳**|
|---|---|---|
|**排列 / 组合 / 子集**|100分 / 200分|员工排班、选课组合、任务打包、拼凑目标金额|
|**树形 / 网格路径搜索**|200分|二维矩阵搜单词、机器人探路、限制步数/障碍物的路径枚举|
|**字符串分割问题**|100分 / 200分|IP 地址复原、回文子串切分、词典分词|
|**资源分配与任务调度**|**200分超高频**|将 $K$ 个任务分配给 $M$ 台服务器/处理器，求最小化最大耗时（**强依赖剪枝**）|

> **可以安全跳过的部分**：过于冷门的竞赛向搜索（如双向 A*、DLX 舞蹈链解数独等）在 OD 中几乎不考，把精力放在上面的标准模板和**剪枝技巧**上性价比最高。

# 3. Go 语言通用解题模板与步骤拆解

回溯的本质就是把**选择过程画成一棵树**，用 Go 的闭包函数 `var backtrack func(...)` 来写最简洁。无论什么题，死磕下面这 **4 步框架**：

```go
// 通用回溯模板（以组合/子集类为例）
func template(nums []int) [][]int {
    var res [][]int
    var path []int // 记录当前路径

    // 1. 确定递归函数参数（startIndex 控制组合不回头，used 数组控制排列/去重）
    var backtrack func(startIndex int)
    backtrack = func(startIndex int) {
        // 2. 终止条件 & 收集结果
        if 满足收集条件 {
            // 【关键避坑】：Go 切片底层共享内存，必须拷贝一份再存入 res！
            res = append(res, append([]int(nil), path...))
            return
        }

        // 3. 单层搜索逻辑（横向遍历所有可选分支）
        for i := startIndex; i < len(nums); i++ {
            // 可选：在这里写【剪枝】或【同层去重】逻辑
            // if 满足剪枝条件 { continue / break }

            // (a) 做选择
            path = append(path, nums[i])
            // (b) 递归（纵向深入下一层）
            backtrack(i + 1)
            // (c) 撤销选择（回溯，恢复现场）
            path = path[:len(path)-1]
        }
    }

    backtrack(0)
    return res
}
```

# 4. 经典题

## LeetCode 77. 组合

### 核心考点

- 回溯算法（组合模型：`startIndex` 控制不回头）
    
- 可行性剪枝（剩余元素个数不足时提前终止循环）
    
- Go 切片深拷贝（避免底层数组共享导致结果被覆盖）
    

### 核心直觉与模型

组合不讲顺序（`[1,2]` 和 `[2,1]` 是同一个），不能每次从头选，必须规定“只能往右选”。

- **向右抓牌模型**：站在数字 `start` 位置，每次只从它自己和右边抓牌凑够 `k` 张；抓满 `k` 张就拍照存档，然后把最后一张牌放回去，换下一张试。
    
- **物理参照（剩余牌数不够凑满）**：
    
    - 当前手里已有 `len(path)` 张牌，还需要 `k - len(path)` 张。
        
    - 从 `i` 到 `n` 一共只剩 `n - i + 1` 张牌。
        
    - 只要 `len(path) + (n - i + 1) < k`，后面全拿也凑不齐，直接剪掉整条分支。
        
    

### 算法步骤

1. 初始化结果集 `res [][]int` 和当前路径 `path []int`。
    
2. 定义闭包函数 `backtrack(start int)`，表示当前层从 `start` 开始枚举。
    
3. 终止条件：当 `len(path) == k` 时，深拷贝 `path` 存入 `res` 并返回。
    
4. `for i := start; i <= n-(k-len(path))+1; i++`（将剪枝直接写进循环上界）。
    
5. 做选择 `path = append(path, i)` -> 递归 `backtrack(i + 1)` -> 撤销选择 `path = path[:len(path)-1]`。
    

### Go 标杆代码

```go
func combine(n int, k int) [][]int {
	var res [][]int
	var path []int

	var backtrack func(start int)
	backtrack = func(start int) {
		// 1. 凑满 k 个，深拷贝收集结果
		if len(path) == k {
			res = append(res, append([]int(nil), path...))
			return
		}

		// 2. 剪枝上界：剩余元素必须够凑满 k - len(path) 个
		need := k - len(path)
		for i := start; i <= n-need+1; i++ {
			// 3. 做选择 -> 递归 -> 撤销选择
			path = append(path, i)
			backtrack(i + 1)
			path = path[:len(path)-1]
		}
	}

	backtrack(1)
	return res
}
```

**易错点与边界避坑**

- 循环上界 `i <= n - need + 1` 容易漏掉 `+1`，如果不确定，写成 `if len(path)+(n-i+1) < k { break }` 更不容易出错。
    
- 绝对不能写 `res = append(res, path)`，必须用 `append([]int(nil), path...)`。
    

## LeetCode 46. 全排列

### 核心考点

- 回溯算法（排列模型：`for i := 0` 每次从头扫描）
    
- 状态标记数组（`used []bool` 记录已使用元素）
    

### 核心直觉与模型

排列讲究顺序（`[1,2]` 和 `[2,1]` 是两种），所以每一层都要看一遍**所有数字**，但同一个数字在一条路径里只能用一次。

- **座位排队模型**：有 `n` 个空座位，每个座位都可以在“还没上场的人”里挑一个坐下。用 `used[i]` 当花名册，勾掉的不能再坐，起身离开时把勾擦掉。
    

### 算法步骤

1. 初始化 `res [][]int`、`path []int` 和标记数组 `used := make([]bool, len(nums))`。
    
2. 定义无参闭包 `backtrack()`。
    
3. 终止条件：`len(path) == len(nums)` 时，深拷贝 `path` 存入 `res` 并返回。
    
4. `for i := 0; i < len(nums); i++`：若 `used[i]` 为 `true` 则跳过。
    
5. 标记 `used[i] = true` -> `path` 追加 `nums[i]` -> 递归 `backtrack()` -> 撤销 `path` 和 `used[i] = false`。
    

### Go 标杆代码

```go
func permute(nums []int) [][]int {
	var res [][]int
	var path []int
	used := make([]bool, len(nums))

	var backtrack func()
	backtrack = func() {
		// 1. 所有位置都填满，收集结果
		if len(path) == len(nums) {
			res = append(res, append([]int(nil), path...))
			return
		}

		// 2. 排列每层都从 0 开始选
		for i := 0; i < len(nums); i++ {
			if used[i] {
				continue
			}
			// 3. 做选择（打勾 + 入路径）
			used[i] = true
			path = append(path, nums[i])
			backtrack()
			// 4. 撤销选择（出路径 + 擦勾）
			path = path[:len(path)-1]
			used[i] = false
		}
	}

	backtrack()
	return res
}
```

**复杂度分析**

- 时间复杂度 $O(n \times n!)$（共有 $n!$ 个排列，每次拷贝耗时 $O(n)$），空间复杂度 $O(n)$（递归栈深度）。
    

## LeetCode 47. 全排列 II

### 核心考点

- 回溯算法（含重复元素的全排列）
    
- **排序 + 树层去重**（`!used[i-1]` 剪枝）
    

### 核心直觉与模型

数组里如果有重复数字（比如两个 `1`），直接用全排列模板会产生完全相同的重复路径。

- **排排坐禁替身模型**：先把数组**排序**让相同的数字挨在一起。在**同一层**挑选当前位置的数字时，如果前一个和当前一模一样（`nums[i] == nums[i-1]`），并且前一个**没被用过**（`!used[i-1]`），说明前一个刚刚在当前位置被选过、且已经回溯撤销了；如果现在再选当前这个，走出来的后续分支会和刚才一模一样，直接跳过。
    

### 算法步骤

1. 先对 `nums` 排序：`sort.Ints(nums)`。
    
2. 初始化 `res`、`path`、`used := make([]bool, len(nums))`。
    
3. 终止条件：`len(path) == len(nums)` 时深拷贝存入 `res`。
    
4. 在 `for i := 0; i < len(nums); i++` 中增加两道拦截：
    
    - `if used[i] { continue }`（同一树枝不能重复用自己）
        
    - `if i > 0 && nums[i] == nums[i-1] && !used[i-1] { continue }`（同一树层跳过重复替身）
        
    
5. 标准做选择 -> 递归 -> 撤销选择。
    

### Go 标杆代码

```go
import "sort"

func permuteUnique(nums []int) [][]int {
	// 1. 必须先排序，让重复元素相邻
	sort.Ints(nums)
	var res [][]int
	var path []int
	used := make([]bool, len(nums))

	var backtrack func()
	backtrack = func() {
		if len(path) == len(nums) {
			res = append(res, append([]int(nil), path...))
			return
		}

		for i := 0; i < len(nums); i++ {
			// 2. 跳过当前路径已使用的元素
			if used[i] {
				continue
			}
			// 3. 树层去重：前一个相同元素刚被撤销未使用，跳过避免重复分支
			if i > 0 && nums[i] == nums[i-1] && !used[i-1] {
				continue
			}
			used[i] = true
			path = append(path, nums[i])
			backtrack()
			path = path[:len(path)-1]
			used[i] = false
		}
	}

	backtrack()
	return res
}
```

**华为 OD 考场关联**

- 只要题目要求“去重全排列”或“带重复字符的字符串全排列”（如 OD 经典字符串排列/组合题），闭着眼睛直接套 `sort.Ints` + `!used[i-1]`。
    

## LeetCode 39. 组合总和

### 核心考点

- 回溯算法（元素可重复使用的组合模型：`backtrack(i)`）
    
- 排序 + 提前 `break` 剪枝
    

### 核心直觉与模型

每个数字可以无限次使用，但最终组合不能重复（如 `[2,2,3]` 和 `[2,3,2]` 只算一个）。

- **倒水凑容量模型**：手里有一个容量为 `remain` 的水杯，每次选一种规格的勺子（数字）往里倒；因为同一种勺子可以连着用，递归时下一层依然从当前 `i` 开始（而不是 `i+1`），保证只往后选不回头。
    
- **物理参照（有序超限即停）**：提前把勺子从小到大排好序，只要当前勺子已经比剩余容量大（`candidates[i] > remain`），后面的勺子只会更大，直接 `break` 砍掉后面所有循环。
    

### 算法步骤

1. 先对 `candidates` 排序：`sort.Ints(candidates)`。
    
2. 定义 `backtrack(start int, remain int)`。
    
3. 终止条件：`remain == 0` 时深拷贝 `path` 存入 `res` 并返回。
    
4. `for i := start; i < len(candidates); i++`：若 `candidates[i] > remain`，直接 `break`。
    
5. 做选择 -> 递归 `backtrack(i, remain-candidates[i])` -> 撤销选择。
    

### Go 标杆代码

```go
import "sort"

func combinationSum(candidates []int, target int) [][]int {
	// 1. 排序，为 break 剪枝做准备
	sort.Ints(candidates)
	var res [][]int
	var path []int

	var backtrack func(start int, remain int)
	backtrack = func(start int, remain int) {
		// 2. 刚好凑满，收集结果
		if remain == 0 {
			res = append(res, append([]int(nil), path...))
			return
		}

		for i := start; i < len(candidates); i++ {
			// 3. 剪枝：有序数组中当前数已超限，后面直接不用看
			if candidates[i] > remain {
				break
			}
			path = append(path, candidates[i])
			// 4. 元素可重复使用，下一层依然从 i 开始
			backtrack(i, remain-candidates[i])
			path = path[:len(path)-1]
		}
	}

	backtrack(0, target)
	return res
}
```

**易错点与边界避坑**

- 因为是**可重复使用**，递归传的是 `i` 而不是 `i + 1`。
    
- 剪枝条件写成 `break` 的前提是数组**已经排序**；如果没排序，只能写 `continue` 且效率低得多。
    

## LeetCode 78. 子集

### 核心考点

- 回溯算法（收集整棵决策树的所有节点）
    
- 组合模型的极简变体（无特定终止条件）
    

### 核心直觉与模型

组合和排列问题通常只收集决策树的**叶子节点**，而子集问题要把决策树上走过的**每一个节点**（包括空集根节点）都拍照存档。

- **走过路过皆存档**：每次一进入 `backtrack`，什么都不用判断，直接把当前的 `path` 深拷贝一份塞进 `res`，然后继续往后选。
    

### 算法步骤

1. 初始化 `res [][]int` 和 `path []int`。
    
2. 定义 `backtrack(start int)`。
    
3. **函数入口直接收集结果**：`res = append(res, append([]int(nil), path...))`（不要写 `return`）。
    
4. `for i := start; i < len(nums); i++`：做选择 -> 递归 `backtrack(i + 1)` -> 撤销选择。
    

### Go 标杆代码

```go
func subsets(nums []int) [][]int {
	var res [][]int
	var path []int

	var backtrack func(start int)
	backtrack = func(start int) {
		// 1. 收集树上的每一个节点（包含空集），收集完不要 return
		res = append(res, append([]int(nil), path...))

		// 2. 向后枚举所有分支（i == len(nums) 时自然结束递归）
		for i := start; i < len(nums); i++ {
			path = append(path, nums[i])
			backtrack(i + 1)
			path = path[:len(path)-1]
		}
	}

	backtrack(0)
	return res
}
```

**复杂度分析**

- 时间复杂度 $O(n \times 2^n)$（共有 $2^n$ 个子集），空间复杂度 $O(n)$（递归栈深度）。
    

## LeetCode 79. 单词搜索

### 核心考点

- 二维网格 DFS + 回溯（上下左右四方向试探）
    
- 原地标记访问状态（省去额外 `visited` 二维数组）
    

### 核心直觉与模型

在二维字符网格里找一条连通路径拼出目标单词 `word`，同一格子不能走两次。

- **踩脚印过桥模型**：从每个起点出发，每踩进一个符合当前字母的格子，就在原地盖个章（如临时改成 `'#'`）防止自己绕回来踩；然后向上下左右四个方向试探下一个字母。如果四个方向都走不通，退回一步并把印章擦掉（恢复原字母），方便其他路径再经过这里。
    

### 算法步骤

1. 获取网格行数 `m`、列数 `n`，定义四方向偏移量 `dirs := [4][2]int{{-1,0},{1,0},{0,-1},{0,1}}`。
    
2. 定义 `dfs(r, c, idx int) bool`：
    
    - 若越界或 `board[r][c] != word[idx]`，直接返回 `false`。
        
    - 若 `idx == len(word)-1`，说明最后一个字母也匹配成功，返回 `true`。
        
    - **做选择（原地标记）**：暂存 `tmp := board[r][c]`，设为 `'#'`。
        
    - 枚举四方向递归，只要有一个返回 `true` 就直接返回 `true`。
        
    - **撤销选择（恢复现场）**：`board[r][c] = tmp`，返回 `false`。
        
    
3. 双重循环遍历网格每个格子作为起点，任一成功则返回 `true`。
    

### Go 标杆代码

```go
func exist(board [][]byte, word string) bool {
	m, n := len(board), len(board[0])
	dirs := [4][2]int{{-1, 0}, {1, 0}, {0, -1}, {0, 1}}

	var dfs func(r, c, idx int) bool
	dfs = func(r, c, idx int) bool {
		// 1. 越界或字符不匹配（已访问过的 '#' 也会在这里被直接拦截）
		if r < 0 || r >= m || c < 0 || c >= n || board[r][c] != word[idx] {
			return false
		}
		// 2. 匹配到单词最后一个字符，成功找到
		if idx == len(word)-1 {
			return true
		}

		// 3. 做选择：原地修改标记为已访问
		tmp := board[r][c]
		board[r][c] = '#'

		// 4. 向四个方向试探
		for _, d := range dirs {
			if dfs(r+d[0], c+d[1], idx+1) {
				return true
			}
		}

		// 5. 撤销选择：恢复现场，避免影响其他起点路径
		board[r][c] = tmp
		return false
	}

	for i := 0; i < m; i++ {
		for j := 0; j < n; j++ {
			if dfs(i, j, 0) {
				return true
			}
		}
	}
	return false
}
```

**华为 OD 考场关联**

- 这道题是 OD 200 分“二维矩阵找字符串/路径”的直接母题。在 OD 机考 ACM 模式下，注意若题目需要保留原矩阵不被修改，或者输入字符可能包含 `'#'`，改用独立的 `visited := make([][]bool, m)` 数组会更稳妥。