### 听课感想
#### 递归
重复性

#### 分治、回溯
本质是递归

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
- [ ] permutations II (0)
- [x] minimum depth of binary tree (0) - 20分钟
- [x] serialize and deserialize binary tree (0) - 45分钟
- [x] intersection of two arrays ii (0)

#### 03/16
- [ ] sqrt


---

### 回顾
#### Keep
#### Problem
#### Try