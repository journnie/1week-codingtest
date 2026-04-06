# Day 2 BFS/DFS

## 범용 템플릿 4가지

### 1. BFS 격자 최단거리 템플릿

```python
from collections import deque

def bfs(grid):
    N, M = len(grid), len(grid[0])
    dx, dy = [0,0,-1,1], [-1,1,0,0]
    queue = deque([(시작x, 시작y, 초기값)])
    visited = [[False]*M for _ in range(N)]
    visited[시작x][시작y] = True

    while queue:
        x, y, val = queue.popleft()
        if 종료조건: return val
        for d in range(4):
            nx, ny = x+dx[d], y+dy[d]
            if 0 <= nx < N and 0 <= ny < M:
                if not visited[nx][ny] and 이동가능:
                    visited[nx][ny] = True   # 넣을 때 체크!
                    queue.append((nx, ny, val+1))
    return -1
```

**적용 가능**: 미로 최단거리, 게임 맵 최단거리, 토마토(다중 시작 변형), 최소 이동 횟수

---

### 2. DFS 격자 탐색 템플릿 (연결 요소)

```python
def count_groups(grid):
    N, M = len(grid), len(grid[0])
    dx, dy = [0,0,-1,1], [-1,1,0,0]
    count = 0

    def dfs(x, y):
        grid[x][y] = 0
        for d in range(4):
            nx, ny = x+dx[d], y+dy[d]
            if 0 <= nx < N and 0 <= ny < M and grid[nx][ny] == 1:
                dfs(nx, ny)

    for i in range(N):
        for j in range(M):
            if grid[i][j] == 1:
                count += 1
                dfs(i, j)
    return count
```

**적용 가능**: 섬의 개수, 단지 번호 붙이기, 영역 크기, 색칠 문제

---

### 3. DFS 재귀 탐색 템플릿 (경우의 수)

```python
def count_cases(items, target):
    count = 0

    def dfs(idx, current):
        nonlocal count
        if idx == len(items):
            if current == target:
                count += 1
            return
        dfs(idx+1, current + items[idx])   # 선택 A
        dfs(idx+1, current - items[idx])   # 선택 B

    dfs(0, 0)
    return count
```

**적용 가능**: 타겟 넘버, 부분집합의 합, +/- 조합

---

### 4. DFS 백트래킹 템플릿 (조합/순열)

```python
def combinations(items, target_len):
    results = []

    def dfs(start, path):
        if len(path) == target_len:
            results.append(path[:])    # 복사 필수!
            return
        for i in range(start, len(items)):
            path.append(items[i])
            dfs(i+1, path)             # 조합: i+1
            path.pop()                 # 백트래킹

    dfs(0, [])
    return results
# 순열: range(0, len(items)) + 중복 체크
```

**적용 가능**: 조합(nCr), 순열(nPr), N-Queen, 로또

---

## 문제별 최종 코드

### Q1. 섬의 개수 (Silver II) — DFS 격자 템플릿 적용

| 3칸       | 채운 값                                |
| --------- | -------------------------------------- |
| 시작점    | grid[i][j] == 1인 모든 곳 (이중 for문) |
| 종료 조건 | 전체 순회 끝 → count 반환              |
| 다음 노드 | grid[nx][ny] == 1 (땅이면 계속)        |

```python
def solution(grid):
    N, M = len(grid), len(grid[0])
    dx, dy = [0,0,-1,1], [-1,1,0,0]
    count = 0

    def dfs(x, y):
        grid[x][y] = 0
        for d in range(4):
            nx, ny = x+dx[d], y+dy[d]
            if 0 <= nx < N and 0 <= ny < M and grid[nx][ny] == 1:
                dfs(nx, ny)

    for i in range(N):
        for j in range(M):
            if grid[i][j] == 1:
                count += 1
                dfs(i, j)
    return count
```

---

### Q2. 미로 최단거리 (Silver I) — BFS 템플릿 적용

| 3칸       | 채운 값                         |
| --------- | ------------------------------- |
| 시작점    | (0, 0), dist=1                  |
| 종료 조건 | x==N-1 and y==M-1 도착          |
| 다음 노드 | not visited and grid[nx][ny]==1 |

```python
from collections import deque

def solution(grid):
    N, M = len(grid), len(grid[0])
    dx, dy = [0,0,-1,1], [-1,1,0,0]
    queue = deque([(0, 0, 1)])
    visited = [[False]*M for _ in range(N)]
    visited[0][0] = True

    while queue:
        x, y, dist = queue.popleft()
        if x == N-1 and y == M-1:
            return dist
        for d in range(4):
            nx, ny = x+dx[d], y+dy[d]
            if 0 <= nx < N and 0 <= ny < M:
                if not visited[nx][ny] and grid[nx][ny] == 1:
                    visited[nx][ny] = True
                    queue.append((nx, ny, dist+1))
    return -1
```

---

### Q3. 타겟 넘버 (Silver II) — DFS 재귀 템플릿 적용

| 3칸       | 채운 값                             |
| --------- | ----------------------------------- |
| 시작점    | idx=0, current_sum=0                |
| 종료 조건 | idx == len(numbers)이면 target 비교 |
| 분기      | +numbers[idx] 또는 -numbers[idx]    |

```python
def solution(numbers, target):
    count = 0

    def dfs(idx, current_sum):
        nonlocal count
        if idx == len(numbers):
            if current_sum == target:
                count += 1
            return
        dfs(idx+1, current_sum + numbers[idx])
        dfs(idx+1, current_sum - numbers[idx])

    dfs(0, 0)
    return count
```

---

### Q4. 토마토 (Gold V) — BFS 다중 시작점 변형

| 3칸       | 채운 값                            |
| --------- | ---------------------------------- |
| 시작점    | 모든 grid[i][j]==1을 큐에 한꺼번에 |
| 종료 조건 | BFS 끝난 후 0이 남아있으면 -1      |
| 다음 노드 | grid[nx][ny] == 0 (안 익은 것만)   |

```python
from collections import deque

def solution(grid):
    N, M = len(grid), len(grid[0])
    dx, dy = [0,0,-1,1], [-1,1,0,0]
    queue = deque()

    for i in range(N):
        for j in range(M):
            if grid[i][j] == 1:
                queue.append((i, j, 0))

    max_dist = 0
    while queue:
        x, y, dist = queue.popleft()
        for d in range(4):
            nx, ny = x+dx[d], y+dy[d]
            if 0 <= nx < N and 0 <= ny < M and grid[nx][ny] == 0:
                grid[nx][ny] = 1
                queue.append((nx, ny, dist+1))
                max_dist = max(max_dist, dist+1)

    for row in grid:
        if 0 in row:
            return -1
    return max_dist
```
