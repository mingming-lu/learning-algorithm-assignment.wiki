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
- [ ] sqrt (0)
  - [ ] 二分法
  - [ ] 牛顿迭代法
- [ ] Pow(x, n) (0)
- [ ] permutations II (0)
- [ ] sliding window maximum (1)
- [ ] n-queen (0)
- [ ] majority element (0)
- [ ] letter combinations of a phone number (0)

#### 03/17
- [ ] best time to buy and sell stock ii (0)
- [ ] generate parentheses (0)
- [ ] number of islands (1)
- [ ] 3 sum (1)
- [ ] search in rotated sorted array (0)


---

### 回顾
#### Keep
#### Problem
#### Try