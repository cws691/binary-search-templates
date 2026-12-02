# 二分查找模板到底有几套：为什么你总写错？mid 什么时候要 +1？（三种写法对照与死循环避坑）

背两套就够用。网上关于二分查找模板的说法从三套到六套都有，口径不同，指向的核心写法高度重合：选哪套，取决于你要找的是“确定的值”还是“分界点”。这篇文章把几种主流口径对齐，给出两套可以直接套用的实用模板，解释死循环和差一问题到底怎么产生，再补上各语言内置 API 和那些看不出来的二分题。

> **学习速览**：模板要配着题目练才记得住。AlgoMonster（算法刷题平台）把模板库（约 48 个可复用模板）、决策流程图和 Speedrun 快速检测做成了按专题走的路线，分免费、年付、终身三档；它只覆盖数据结构与算法，不含系统设计，冲刺资深岗位需要另配系统设计资源。👉 [查看 AlgoMonster 当前套餐与价格](https://algo.monster/subscribe?fpr=li69)

## 模板到底有几套？先把三种口径对齐

同一件事，三份资料给了三个数字，先对齐再谈怎么选。

| 口径 | 分法 | 出处 |
| --- | --- | --- |
| 六款 | 3 种基础模板（while 条件分别为 `left <= right`、`left < right`、`left + 1 < right`）× 找左边界 / 找右边界两个变体 | LeetCode 站内讨论帖（2022 年 5 月，1.5 万+ 赞） |
| 三模板 | 就是上面那三种基础写法，按循环条件划分 | CSDN 教程（2020 年 7 月） |
| 两套 | 按 mid 取整方式和区间更新规则划分，专门针对“找分界点” | 掘金总结（2022 年 4 月），源自 ACM 选手 acw_yxc 的归纳 |

对应关系很清楚：六款是给“找确定值、找边界”场景的完整目录，两套是“找分界点”类问题的精简版。你不需要都背，但要知道每套解决什么。

## 两套实用模板：只差一个“mid 要不要 +1”

两套模板都建立在左闭右闭区间 `[left, right]` 上，循环条件统一写 `left < right`，退出时一定有 `left == right`，退出后统一检查 `nums[left]` 是否符合要求。差别只有两处：mid 怎么取整，区间怎么更新。

**模板一：答案落在右半区。** `mid` 向下取整，不加 1；更新规则是 `left = mid + 1; right = mid`。找“第一个大于等于 target 的位置”时，check 条件就是 `nums[mid] < target`。

python
def search_first(nums, target):
    left, right = 0, len(nums) - 1
    while left < right:
        mid = (left + right) // 2        # 向下取整
        if nums[mid] < target:           # 答案落在 [mid+1, right]
            left = mid + 1
        else:                            # 答案落在 [left, mid]
            right = mid
    return left if nums[left] == target else -1


**模板二：答案落在左半区。** `mid` 向上取整，必须加 1；更新规则是 `right = mid - 1; left = mid`。找“最后一个小于等于 target 的位置”时，向右走的条件是 `nums[mid] <= target`。

python
def search_last(nums, target):
    left, right = 0, len(nums) - 1
    while left < right:
        mid = (left + right + 1) // 2    # 向上取整，防死循环
        if nums[mid] <= target:          # 答案落在 [mid, right]
            left = mid
        else:                            # 答案落在 [left, mid-1]
            right = mid - 1
    return left if nums[left] == target else -1


选题时先由题目确定 check(mid) 和答案落在哪半区：target 属于右半区间就用模板一，属于左半区间就用模板二。LC 34（在排序数组中查找元素的第一个和最后一个位置）就是两套各跑一次：模板一找左边界，模板二找右边界。LC 69（x 的平方根）用模板二，check 写成 `mid > x // mid`，用除法代替 `mid * mid`，避免平方溢出：

python
def mySqrt(x):
    left, right = 0, x
    while left < right:
        mid = (left + right + 1) // 2
        if mid > x // mid:
            right = mid - 1
        else:
            left = mid
    return left


**模板二的 mid 为什么必须 +1？** 看一个反例。`nums = [3, 4]`，target 为 4。如果 `mid = (left + right) / 2` 不加 1：第一次查找 `left = 0, right = 1, mid = 0`，比较得到 `nums[mid] < target`，更新 `left = mid`，left 还是 0；第二次查找进入完全相同的分支，死循环。改成 `(left + right + 1) / 2` 后 mid 算出来是 1，`left = mid` 直接退出循环。

也可以从边界理解：这两套模板最后都会收缩到区间 `[left, left+1]` 里做最后一次 check。模板一的 mid 算出来等于 left，模板二的 mid 算出来等于 right，各自保证区间每轮都严格缩小。

这两套的优势，掘金那篇总结讲得很直白：退出时 `left == right`，不用考虑循环结束该返回 left 还是 right；循环条件统一用 `<`，不用再纠结 `<` 还是 `<=`；而且特别适合求分界点的问题。

## 为什么你总写错：死循环、溢出和模板失灵

**死循环的机理。** Python 的 `//` 是向下取整。当 `left = 1, right = 2` 时，`mid = (1 + 2) // 2 = 1`。这时如果某个分支写了 `left = mid`，left、right、mid 三个值全都不变，下一轮还是进同一个分支，永远出不去。模板二加 1 就是为了在这种边界上让区间继续收缩。

**要不要 +1 的判断原则。** 每次循环都要去掉一个不可能的区间。写 `left = mid + 1`，等于下了一个断言：我的搜索目标不可能是 `nums[mid]`，从下一轮起彻底排除它；写 `left = mid` 则是把它留在候选里。先想清楚你的 check 排除了谁，加不加 1 就不是玄学。

**溢出。** C++ 和 Java 里 `(l + r)` 可能爆 int，阿里云 2024 年的教程专门强调这一点“有点危险”，统一写 `l + (r - l) / 2`。LC 69 的 `mid * mid` 换成 `mid > x / mid` 或改用 long long。LC 154（含重复元素的旋转数组找最小值）还有个细节：`nums[mid] == nums[r]` 时执行 `--r`，因为此时无法判断最小值在哪半边，但去掉 `nums[r]` 不影响答案存在。

**模板并不通用。** 模板默认搜索空间是整数、离散的。实数上的二分（比如浮点精度的平方根）要改用精度控制来终止，直接套整数模板会失灵。

## 三种基础模板速览：循环条件决定后处理

| 循环条件 | 区间 | 结束状态 | 后处理 |
| --- | --- | --- | --- |
| `left <= right` | `[left, right]` 闭区间 | `left > right` | 无，未找到返回 -1 |
| `left < right` | `[left, right)` 左闭右开 | `left == right` | 检查 `nums[left]`，注意 left 可能等于 `len(nums)` |
| `left + 1 < right` | `[left, right]` | `left + 1 == right` | 分别检查 `nums[left]` 和 `nums[right]` |

python
# 模板一：闭区间，找确定的值
def binarySearch(nums, target):
    left, right = 0, len(nums) - 1
    while left <= right:
        mid = (left + right) // 2
        if nums[mid] == target:
            return mid
        elif nums[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    return -1


python
# 模板二：左闭右开，结束时需要后处理
def binarySearch(nums, target):
    left, right = 0, len(nums)
    while left < right:
        mid = (left + right) // 2
        if nums[mid] == target:
            return mid
        elif nums[mid] < target:
            left = mid + 1
        else:
            right = mid
    if left != len(nums) and nums[left] == target:
        return left
    return -1


python
# 模板三：保留左右邻居，循环外检查两端
def binarySearch(nums, target):
    left, right = 0, len(nums) - 1
    while left + 1 < right:
        mid = (left + right) // 2
        if nums[mid] == target:
            return mid
        elif nums[mid] < target:
            left = mid
        else:
            right = mid
    if nums[left] == target:
        return left
    if nums[right] == target:
        return right
    return -1


各自的落点：模板一适合在数组里找一个确定的目标值（LC 704）；模板二适合找插入位置和边界（LC 278 第一个错误版本）；模板三的终止条件保证 left 和 right 无法相等，所以不需要担心死循环，适合需要访问当前索引直接左右邻居的场景（LC 658 找最接近的 k 个数）。LC 374 猜数字这种直白的题，三套都能用。

## 各语言内置 API：能用库就别手写

| 语言 | 查找目标元素 | 第一个大于等于目标 | 第一个大于目标 |
| --- | --- | --- | --- |
| C++ | `binary_search` | `lower_bound` | `upper_bound` |
| Java | `binarySearch` | 无 | 无 |
| Python | `bisect` | `bisect_left` | `bisect_right` |

Java 没有查询左右边界的 API，主 Java 的同学必须自己写模板。Python 这边要分清两个函数：假设有序数组里有若干个相同的值，`bisect_left` 指向相同值最左边的一个；`bisect_right` 指向相同值最右边再后面一位，注意，不是最后一个，而是更后面一位。

## 那些“看不出来的二分题”

明显的二分题一眼就能认出来，难的是下面这类。识别套路是问一句：解空间单调吗？

- **LC 475 供暖器**：最小半径多少才能覆盖？半径从 0 增大到足够大，覆盖与否的变化是单调的，二分这个半径。
- **LC 1011 D 天内送达包裹**：每天运多少才能 D 天运完？运量从 0 到无穷大的过程中，恰好有一个临界点，同样单调。
- **LC 778 水位上升的泳池中游泳**：水位随时间上升，从 1 到最大值之间找最小可行深度，二分加上 BFS 判断连通性。

遇到“求最小满足值”的题目，先问解空间是否单调，单调就可以二分，这是这类题的通用入口。旋转数组系列（LC 33 / 153 / 154 / 81）是另一类坑：旋转之后很难直接判定 target 落在上半区间还是下半区间，需要额外判断旋转情况。LC 153 还代表了一种新目标：找“不确定的值”——值肯定存在但不知道是几，类似的场景还有用版本控制工具二分定位第一个引入 bug 的提交。

这类题最有效的练法是按专题集中刷，而不是东一题西一题。👉 [到 AlgoMonster 按二分查找专题走一遍模板和配套题](https://algo.monster?fpr=li69)

## FAQ：写二分最常见的四个问题

**终止条件写 `<=` 还是 `<`？** 取决于区间定义。闭区间 `[left, right]` 且更新带 ±1 时，`left == right` 区间仍有效，要再比较一次，用 `<=`。前面那两套实用模板统一用 `<`，因为退出后统一检查 `nums[left]`。

**mid 什么时候要 +1？** 更新规则里出现 `left = mid`（没有减 1）时，mid 必须向上取整，否则区间收缩到 `[left, left+1]` 时会原地打转，前面 `[3, 4]` 的反例就是这个情况。

**bisect_left 和 bisect_right 差在哪？** 一句话记：相同值有多个时，`bisect_left` 指向最左边一个，`bisect_right` 指向最右边那个的再后面一位。

**六款模板都要背吗？** 不用。那篇博客的观点很明确：背模板不可取，关键在理解原理。LeetCode 帖的原话是“二分查找模板不是最重要的，二分建模思路才是核心”。理解了 check 和区间收缩，你甚至可以像 acw_yxc 那样把一切归结为两套。

## 最后怎么选

按目标选模板：找确定的值，用 `left <= right` 的模板一；找分界点或边界，用两套实用模板之一，答案在右半区选向下取整那套，在左半区选向上取整那套；需要访问左右邻居，用 `left + 1 < right` 的模板三。下次拿到题先问自己两个问题：check 是什么？答案落在哪半区？模板自然就定下来了。

动手前再确认两件事：先用免费版跑通几道二分题，确认这种“流程图定位模板、模板配题”的学习方式适合你；另外记着它不含系统设计，冲刺资深岗位要另做安排。👉 [打开 AlgoMonster 订阅页，从免费版开始对比](https://algo.monster/subscribe?fpr=li69)
