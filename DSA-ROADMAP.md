# 通用算法路线：Hot 100 → 未见题迁移 → 笔试

通用算法线服务于 LeetCode/NeetCode 算法题、国内大厂限时笔试和面试手撕。主干采用力扣官方[热题 100](https://leetcode.cn/studyplan/top-100-liked/)。本路线记录 **2026-09-30 快照**：按官方页面的 17 个专题固定 100 题；官方题单日后若变化，不静默增删或换题，先明确提出版本调整并保留旧版记录。

W1–W12 是掌握阶段，不是自然周。所有 100 题都属于主干；每个官方专题是独立的训练闭环，W 阶段只负责安排先后，不替代专题闭环。

## 阶段映射

| 阶段 | 官方专题 | 题数 | 训练重点 |
|---|---|---:|---|
| W1 | 哈希 | 3 | 哈希建模、键设计、计数与查找 |
| W2 | 双指针、滑动窗口、子串 | 9 | 有序收缩、窗口不变量、前缀计数和字符串窗口 |
| W3 | 普通数组、矩阵 | 9 | 原地变换、区间合并、二维遍历与边界 |
| W4 | 链表 | 14 | 指针重连、快慢指针、反转、归并和缓存结构 |
| W5 | 栈 | 5 | 括号、单调栈、延迟确定和解析状态 |
| W6 | 二分查找、堆 | 9 | 单调性、边界二分、Top-K 与动态中位数 |
| W7 | 二叉树 | 15 | 遍历、递归返回值、BST、路径与树形状态 |
| W8 | 图论 | 4 | 网格搜索、拓扑排序、前缀树 |
| W9 | 回溯 | 8 | 选择树、去重、剪枝和恢复状态 |
| W10 | 贪心算法 | 4 | 局部选择依据、区间调度和反例检验 |
| W11 | 动态规划、多维动态规划 | 15 | 状态、转移、初始化、遍历顺序与压缩 |
| W12 | 技巧 | 5 | 位运算、投票、原地排序与综合限时模拟 |

专题数量核对：3 + 9 + 9 + 14 + 5 + 9 + 15 + 4 + 8 + 4 + 15 + 5 = **100**。各专题列表如下，题号是稳定 ID；标题以该快照的官方中文名称为准。

## W1｜哈希（3）

- [1 两数之和](https://leetcode.cn/problems/two-sum/)
- [49 字母异位词分组](https://leetcode.cn/problems/group-anagrams/)
- [128 最长连续序列](https://leetcode.cn/problems/longest-consecutive-sequence/)

## W2｜双指针、滑动窗口、子串（9）

**双指针（4）**

- [283 移动零](https://leetcode.cn/problems/move-zeroes/)
- [11 盛最多水的容器](https://leetcode.cn/problems/container-with-most-water/)
- [15 三数之和](https://leetcode.cn/problems/3sum/)
- [42 接雨水](https://leetcode.cn/problems/trapping-rain-water/)

**滑动窗口（2）**

- [3 无重复字符的最长子串](https://leetcode.cn/problems/longest-substring-without-repeating-characters/)
- [438 找到字符串中所有字母异位词](https://leetcode.cn/problems/find-all-anagrams-in-a-string/)

**子串（3）**

- [560 和为 K 的子数组](https://leetcode.cn/problems/subarray-sum-equals-k/)
- [239 滑动窗口最大值](https://leetcode.cn/problems/sliding-window-maximum/)
- [76 最小覆盖子串](https://leetcode.cn/problems/minimum-window-substring/)

## W3｜普通数组、矩阵（9）

**普通数组（5）**

- [53 最大子数组和](https://leetcode.cn/problems/maximum-subarray/)
- [56 合并区间](https://leetcode.cn/problems/merge-intervals/)
- [189 轮转数组](https://leetcode.cn/problems/rotate-array/)
- [238 除了自身以外数组的乘积](https://leetcode.cn/problems/product-of-array-except-self/)
- [41 缺失的第一个正数](https://leetcode.cn/problems/first-missing-positive/)

**矩阵（4）**

- [73 矩阵置零](https://leetcode.cn/problems/set-matrix-zeroes/)
- [54 螺旋矩阵](https://leetcode.cn/problems/spiral-matrix/)
- [48 旋转图像](https://leetcode.cn/problems/rotate-image/)
- [240 搜索二维矩阵 II](https://leetcode.cn/problems/search-a-2d-matrix-ii/)

## W4｜链表（14）

- [160 相交链表](https://leetcode.cn/problems/intersection-of-two-linked-lists/)
- [206 反转链表](https://leetcode.cn/problems/reverse-linked-list/)
- [234 回文链表](https://leetcode.cn/problems/palindrome-linked-list/)
- [141 环形链表](https://leetcode.cn/problems/linked-list-cycle/)
- [142 环形链表 II](https://leetcode.cn/problems/linked-list-cycle-ii/)
- [21 合并两个有序链表](https://leetcode.cn/problems/merge-two-sorted-lists/)
- [2 两数相加](https://leetcode.cn/problems/add-two-numbers/)
- [19 删除链表的倒数第 N 个结点](https://leetcode.cn/problems/remove-nth-node-from-end-of-list/)
- [24 两两交换链表中的节点](https://leetcode.cn/problems/swap-nodes-in-pairs/)
- [25 K 个一组翻转链表](https://leetcode.cn/problems/reverse-nodes-in-k-group/)
- [138 随机链表的复制](https://leetcode.cn/problems/copy-list-with-random-pointer/)
- [148 排序链表](https://leetcode.cn/problems/sort-list/)
- [23 合并 K 个升序链表](https://leetcode.cn/problems/merge-k-sorted-lists/)
- [146 LRU 缓存](https://leetcode.cn/problems/lru-cache/)

## W5｜栈（5）

- [20 有效的括号](https://leetcode.cn/problems/valid-parentheses/)
- [155 最小栈](https://leetcode.cn/problems/min-stack/)
- [394 字符串解码](https://leetcode.cn/problems/decode-string/)
- [739 每日温度](https://leetcode.cn/problems/daily-temperatures/)
- [84 柱状图中最大的矩形](https://leetcode.cn/problems/largest-rectangle-in-histogram/)

## W6｜二分查找、堆（9）

**二分查找（6）**

- [35 搜索插入位置](https://leetcode.cn/problems/search-insert-position/)
- [74 搜索二维矩阵](https://leetcode.cn/problems/search-a-2d-matrix/)
- [34 在排序数组中查找元素的第一个和最后一个位置](https://leetcode.cn/problems/find-first-and-last-position-of-element-in-sorted-array/)
- [33 搜索旋转排序数组](https://leetcode.cn/problems/search-in-rotated-sorted-array/)
- [153 寻找旋转排序数组中的最小值](https://leetcode.cn/problems/find-minimum-in-rotated-sorted-array/)
- [4 寻找两个正序数组的中位数](https://leetcode.cn/problems/median-of-two-sorted-arrays/)

**堆（3）**

- [215 数组中的第 K 个最大元素](https://leetcode.cn/problems/kth-largest-element-in-an-array/)
- [347 前 K 个高频元素](https://leetcode.cn/problems/top-k-frequent-elements/)
- [295 数据流的中位数](https://leetcode.cn/problems/find-median-from-data-stream/)

## W7｜二叉树（15）

- [94 二叉树的中序遍历](https://leetcode.cn/problems/binary-tree-inorder-traversal/)
- [104 二叉树的最大深度](https://leetcode.cn/problems/maximum-depth-of-binary-tree/)
- [226 翻转二叉树](https://leetcode.cn/problems/invert-binary-tree/)
- [101 对称二叉树](https://leetcode.cn/problems/symmetric-tree/)
- [543 二叉树的直径](https://leetcode.cn/problems/diameter-of-binary-tree/)
- [102 二叉树的层序遍历](https://leetcode.cn/problems/binary-tree-level-order-traversal/)
- [108 将有序数组转换为二叉搜索树](https://leetcode.cn/problems/convert-sorted-array-to-binary-search-tree/)
- [98 验证二叉搜索树](https://leetcode.cn/problems/validate-binary-search-tree/)
- [230 二叉搜索树中第 K 小的元素](https://leetcode.cn/problems/kth-smallest-element-in-a-bst/)
- [199 二叉树的右视图](https://leetcode.cn/problems/binary-tree-right-side-view/)
- [114 二叉树展开为链表](https://leetcode.cn/problems/flatten-binary-tree-to-linked-list/)
- [105 从前序与中序遍历序列构造二叉树](https://leetcode.cn/problems/construct-binary-tree-from-preorder-and-inorder-traversal/)
- [437 路径总和 III](https://leetcode.cn/problems/path-sum-iii/)
- [236 二叉树的最近公共祖先](https://leetcode.cn/problems/lowest-common-ancestor-of-a-binary-tree/)
- [124 二叉树中的最大路径和](https://leetcode.cn/problems/binary-tree-maximum-path-sum/)

## W8｜图论（4）

- [200 岛屿数量](https://leetcode.cn/problems/number-of-islands/)
- [994 腐烂的橘子](https://leetcode.cn/problems/rotting-oranges/)
- [207 课程表](https://leetcode.cn/problems/course-schedule/)
- [208 实现 Trie（前缀树）](https://leetcode.cn/problems/implement-trie-prefix-tree/)

## W9｜回溯（8）

- [46 全排列](https://leetcode.cn/problems/permutations/)
- [78 子集](https://leetcode.cn/problems/subsets/)
- [17 电话号码的字母组合](https://leetcode.cn/problems/letter-combinations-of-a-phone-number/)
- [39 组合总和](https://leetcode.cn/problems/combination-sum/)
- [22 括号生成](https://leetcode.cn/problems/generate-parentheses/)
- [79 单词搜索](https://leetcode.cn/problems/word-search/)
- [131 分割回文串](https://leetcode.cn/problems/palindrome-partitioning/)
- [51 N 皇后](https://leetcode.cn/problems/n-queens/)

## W10｜贪心算法（4）

- [121 买卖股票的最佳时机](https://leetcode.cn/problems/best-time-to-buy-and-sell-stock/)
- [55 跳跃游戏](https://leetcode.cn/problems/jump-game/)
- [45 跳跃游戏 II](https://leetcode.cn/problems/jump-game-ii/)
- [763 划分字母区间](https://leetcode.cn/problems/partition-labels/)

## W11｜动态规划、多维动态规划（15）

**动态规划（10）**

- [70 爬楼梯](https://leetcode.cn/problems/climbing-stairs/)
- [118 杨辉三角](https://leetcode.cn/problems/pascals-triangle/)
- [198 打家劫舍](https://leetcode.cn/problems/house-robber/)
- [279 完全平方数](https://leetcode.cn/problems/perfect-squares/)
- [322 零钱兑换](https://leetcode.cn/problems/coin-change/)
- [139 单词拆分](https://leetcode.cn/problems/word-break/)
- [300 最长递增子序列](https://leetcode.cn/problems/longest-increasing-subsequence/)
- [152 乘积最大子数组](https://leetcode.cn/problems/maximum-product-subarray/)
- [416 分割等和子集](https://leetcode.cn/problems/partition-equal-subset-sum/)
- [32 最长有效括号](https://leetcode.cn/problems/longest-valid-parentheses/)

**多维动态规划（5）**

- [62 不同路径](https://leetcode.cn/problems/unique-paths/)
- [64 最小路径和](https://leetcode.cn/problems/minimum-path-sum/)
- [5 最长回文子串](https://leetcode.cn/problems/longest-palindromic-substring/)
- [1143 最长公共子序列](https://leetcode.cn/problems/longest-common-subsequence/)
- [72 编辑距离](https://leetcode.cn/problems/edit-distance/)

## W12｜技巧（5）

- [136 只出现一次的数字](https://leetcode.cn/problems/single-number/)
- [169 多数元素](https://leetcode.cn/problems/majority-element/)
- [75 颜色分类](https://leetcode.cn/problems/sort-colors/)
- [31 下一个排列](https://leetcode.cn/problems/next-permutation/)
- [287 寻找重复数](https://leetcode.cn/problems/find-the-duplicate-number/)

## 专题闭环与独立迁移

每个官方专题按以下顺序关闭。主干题用于学习经典模式；未见拓展题用于证明迁移；W12 混合卷用于验证限时笔试能力，三者不互相替代。

1. 完成该专题的 Hot 100 主干题。学习阶段可见专题标签；遇到未掌握知识先教后验，不以未学先修作为失败。
2. 完成 4 道从未见过的拓展题，从 LeetCode 与 NeetCode 的题库选取未见题，分别覆盖直接变体、边界强化、跨模式组合和输入输出或复杂约束；所有拓展题仍只从这两个平台选择。
3. 4 道中至少 3 道在无关键提示下独立建模、实现并通过。接受关键方向、伪代码或代码提示的题仍记录学习证据，但不计独立迁移；不足 3 道时用第 5 道新题替换一项受提示污染的证据并保留其覆盖职责，必要时继续换新题，直到四种职责中至少 3 道独立通过。
4. 按 D+1、D+3、D+7、D+14、D+30、D+60 安排检索或新题复测。复测失败触发针对性补救，不抹去此前题目、代码或平台结果。

学习阶段可以显示知识标签；拓展迁移阶段隐藏算法标签；90 分钟模拟不预先暴露题型。独立实现时先给题意、输入输出、约束、接口、边界和测试规格，由学习者从空文件建模、写伪代码并编码。算法建模有误时先回到反例和正确性，不用 Python 语法补救掩盖；若算法思路成立但语言实现受阻，才补所需容器、标准库、输入输出或复杂度陷阱，并用同构新题复验。

求助可按概念提示、方向提示、伪代码、局部代码、完整参考实现逐级进行；后三类或任何关键算法提示后，当前题不算独立通过。平台 AC、独立实现、本地样例/随机对拍/压力测试、接受提示与否、迁移判断分别记录，不以任一项替代另一项。

## 阶段混合卷与最终门槛

- 每个 W 阶段结束时进行一次覆盖已学题型的混合训练；W12 进行 90 分钟综合模拟。
- 通用算法线最终门槛：连续 3 次 **90 分钟未见混合模拟达到 80%**。模拟不提前展示专题标签，并保留独立完成、正确性、复杂度和边界说明证据。
- 未达门槛时按错误类型补救：建模、算法范式、正确性、复杂度、边界、Python 实现或迁移识别；随后使用新题验证。
- 本路线不包含操作系统、计算机网络、数据库、计算机组成原理等通识内容。笔试训练只覆盖算法、Python 和与 AI 岗位直接相关的数学/AI 内容。

## 来源与更新

- 主干唯一基准：[LeetCode 热题 100 官方计划](https://leetcode.cn/studyplan/top-100-liked/)，本文件为 2026-09-30 快照。
- LeetCode 与 NeetCode 拓展题在分配时逐题记录题号、标题、原始 URL、难度、覆盖职责、是否见过、提示等级、提交和本地验证结果；自拟题明确标为“自拟迁移题”。
- 需要升级官方题单快照时，先比较专题数量与题号集合，再经用户确认生成新版本；不覆盖历史快照和既有进度。
