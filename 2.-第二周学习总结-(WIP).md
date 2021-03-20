### 听课感想
#### 递归
重复性

#### 分治、回溯
本质是递归  
寻找重复性 & 分解出子问题

#### DFS模版
```py3
def dfs(node, visited):
    if node in visited:
        return
    visited.add(node)
    for child in node.children:
        if child not in visited:
            dfs(child, visited)

visited = set()
dfs(root, visited)
```
#### BFS模版
```py3
def bfs(node):
    visited = set()
    level = [node]
    while level:
        for node in level:
            visited.add(node)
        level = [child for node in level for child in node.children]
```

#### Bayer-Moore voting
求解majority elements：
数组中的数分为两种
- 出现次数超过一半 --> 记为 `+`
- 出现次数不超过一半 --> 记为 `-`

所以数组改写可以改写为`[+, +, +, ... -, -]`
最终正负抵消，剩下的为超过一半的数字

---

### 刷题记录
末尾的分钟数为花费在一题上的总时间(解题+看题解+理解+最后自己做出结果的总和)

#### 03/15
- [x] n-ary tree level order traversal (1)
  - [x] DFS
  - [x] BFS
- [x] invert binary tree (0) - 3分钟
- [x] combinations (0) - 45分钟
- [ ] permutations II (0) - 做题+看解析花了25分钟，没能完全理解，明天继续
- [x] minimum depth of binary tree (0) - 20分钟
- [x] serialize and deserialize binary tree (0) - 45分钟
- [x] intersection of two arrays ii (0)

#### 03/16
- [x] sqrt (0) - 36分钟
  - [x] 二分法
  - [x] 牛顿迭代法
- [x] Pow(x, n) (0) - 10 分钟
- [ ] permutations II (0)
- [x] sliding window maximum (1) - 1小时
- [x] n-queen (0) - 1小时30分
- [x] majority element (0) - 30分钟
  - 巧妙解法: Bayer-Moore voting
- [x] letter combinations of a phone number (0) - 8分钟

#### 03/17
- [x] generate parentheses (0) - 11分钟
- [x] number of islands (1) - 10分钟
- [x] 3 sum (1) - 40分钟
- [ ] search in rotated sorted array (0)
- [x] remove outermost parentheses (0) - 41分钟
- [ ] lowest common ancestor of a binary tree (0)

#### 03/18
- [x] fizz buzz (0) - 2分钟
- [x] combinations (1) - 23分钟
- [x] permutations (0) - 5分钟
- [x] permutations II (0) - 30分钟
- [x] invert binary tree (1) - 1分钟
- [x] n-ary tree level order traversal (2) - 20分钟
- [x] n-queen (1) - 45分钟
- [x] intersection of two arrays ii (1) - 2分钟
- [x] move zeros (2) - 15分钟
- [x] top K frequent elements (1) - 6分钟

#### 03/19
- [x] best time to buy and sell stock ii (0) - 3分钟
- [x] assign cookies (0) - 13分钟
- [x] lemonade change (0) - 56分钟
- [x] subsets (0) - 8分钟
- [x] swap nodes in pairs (2) - 2分钟
- [x] min stack (1) - 6分钟
- [x] add digits (0) - 8分钟
  - digital root
- [x] majority element (1) - 3分钟
- [x] Pow(x, n) (1) - 3分钟
  - 注意指数有可能小于0
- [x] lowest common ancestor of a binary tree (0) - 34分钟

#### 03/20
- [x] remove duplicates from sorted array (2) - 3分钟
- [x] search in rotated sorted array (0) - 41分钟
- [x] lowest common ancestor of a binary tree (1) - 7分钟
- [x] n queen (2) - 9分钟
- [x] word ladder (0) - 1小时44分钟

---

### 回顾
#### Keep
- 愈发熟悉python各种库和语法糖的用法
- 更加熟练地运用递归
- 重复做的题还能记得正确的思路

#### Problem
#### Try