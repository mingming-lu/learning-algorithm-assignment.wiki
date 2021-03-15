### 听课感想
#### DFS
模版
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
#### BFS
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


---

### 回顾
#### Keep
#### Problem
#### Try