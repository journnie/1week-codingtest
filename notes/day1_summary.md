# Day 1 구현/시뮬레이션 — 학습 정리

## 오늘 확보한 범용 템플릿 4가지

### 1. 연속 구간 처리 템플릿 (Q1에서 학습)

```python
# 문자열 압축, 연속 중복 제거, 구간 카운팅 등에 재사용
parts = []
cnt = 1
for i in range(1, len(arr)):
    if arr[i] == arr[i-1]:
        cnt += 1
    else:
        parts.append(process(arr[i-1], cnt))  # 이전 구간 처리
        cnt = 1
parts.append(process(arr[-1], cnt))  # ★ 마지막 구간 처리 필수
return "".join(parts)
```

**적용 가능**: 문자열 압축, RLE 인코딩, 연속 중복 제거, 구간 합산

---

### 2. 2차원 배열 변환 템플릿 (Q2에서 학습)

```python
# 90도 시계방향 회전
rotated = [list(row) for row in zip(*matrix[::-1])]

# 이중 for문 버전 (좌표 규칙 이해용)
N = len(matrix)
new = [[0]*N for _ in range(N)]
for i in range(N):
    for j in range(N):
        new[j][N-1-i] = matrix[i][j]  # ★ i와 j 절대 헷갈리지 말 것
```

**적용 가능**: 행렬 회전, 전치, 좌우/상하 반전, 나선형 순회

---

### 3. 격자 이동 시뮬레이션 템플릿 (Q3에서 학습)

```python
# 딕셔너리 방향 매핑 + nx/ny 경계 체크
move = {'U': (0,-1), 'D': (0,1), 'L': (-1,0), 'R': (1,0)}
x, y = 0, 0
for m in commands:
    dx, dy = move[m]
    nx, ny = x + dx, y + dy
    if 0 <= nx < N and 0 <= ny < N:  # ★ 이동 "후" 체크
        x, y = nx, ny
return [x, y]
```

**적용 가능**: BFS/DFS 격자 탐색, 로봇 청소기, 미로 탈출, 뱀 게임

---

### 4. 스택 검증 템플릿 (Q4에서 학습)

```python
# 괄호 검증, 태그 매칭, 수식 유효성 등에 재사용
match = {')': '(', ']': '['}
stack = []
max_depth = 0
for ch in s:
    if ch in match:  # 닫는 괄호
        if not stack or stack.pop() != match[ch]:  # ★ 빈 스택 체크 필수
            return -1
    else:  # 여는 괄호
        stack.append(ch)
        max_depth = max(max_depth, len(stack))  # ★ push할 때 깊이 갱신
return max_depth if not stack else -1  # ★ 잔여 체크
```

**적용 가능**: 괄호 검증, HTML 태그 매칭, 수식 유효성, 프로그래머스 "올바른 괄호"

---

## 문제별 최종 코드

### Q1. 문자열 압축 (Silver V) ✅

**최종 코드:**

```python
def solution(s):
    if not s:
        return ""
    parts = []
    cnt = 1
    for i in range(1, len(s)):
        if s[i] != s[i-1]:
            parts.append(s[i-1] + str(cnt))
            cnt = 1
        else:
            cnt += 1
    parts.append(s[-1] + str(cnt))
    return "".join(parts)
```

**최적화:** `string +=` 반복은 O(N²) → `list + join` 패턴으로 O(N)

---

### Q2. 행렬 회전 (Silver IV) ✅

**최종 코드:**

```python
def solution(matrix):
    N = len(matrix)
    arr = [[0]*N for _ in range(N)]
    for i in range(N):
        for j in range(N):
            arr[j][N-1-i] = matrix[i][j]
    return arr
```

**한 줄 버전:** `[list(r) for r in zip(*matrix[::-1])]`

---

### Q3. 로봇 시뮬레이션 (Silver II) ✅

**최종 코드:**

```python
def solution(n, commands):
    move = {'U': (0,-1), 'D': (0,1), 'L': (-1,0), 'R': (1,0)}
    x, y = 0, 0
    for m in commands:
        dx, dy = move[m]
        nx, ny = x + dx, y + dy
        if 0 <= nx < n and 0 <= ny < n:
            x, y = nx, ny
    return [x, y]
```

**최적화:** `move.index(m)` (O(4)) → 딕셔너리 `move[m]` (O(1))

---

### Q4. 괄호 깊이 (Gold V) ✅

**최종 코드:**

```python
def solution(s):
    max_depth = 0
    pren = {')': '(', ']': '['}
    stack = []
    for p in s:
        if p in pren:
            if not stack or stack.pop() != pren[p]:
                return -1
        else:
            stack.append(p)
            max_depth = max(max_depth, len(stack))
    return max_depth if not stack else -1
```
