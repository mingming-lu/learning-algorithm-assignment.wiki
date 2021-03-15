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
#### 03/15
- [x] n-ary tree level order traversal (1)
  - [x] DFS
  - [x] BFS
- [ ] invert binary tree (0)
- [ ] combinations (0)
- [ ] permutations II (0)
- [ ] minimum depth of binary tree (0)
- [ ] serialize and deserialize binary tree (0)
- [x] intersection of two arrays ii (0)


---

### 回顾
#### Keep
#### Problem
#### Try