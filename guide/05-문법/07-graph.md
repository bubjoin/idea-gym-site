# 07 그래프 탐색 (BFS · DFS)

커리큘럼: 2606, 1260, 2667, 1012, 2178, 7576, 11724, 14940, 1697, 2468, 10026, 1389, 16928, 7569

## 점과 선을 저장하기: 인접 리스트

```python
n, m = map(int, input().split())        # 점 n개, 선 m개
graph = [[] for _ in range(n + 1)]      # 점 번호가 1부터라면 n+1칸
for _ in range(m):
    a, b = map(int, input().split())
    graph[a].append(b)
    graph[b].append(a)                  # 양방향이면 둘 다
```

## BFS 틀 (가까운 곳부터 퍼져나가기)

**최단 거리(선 길이가 모두 같을 때)는 BFS.**

```python
from collections import deque

def bfs(start):
    dist = [-1] * (n + 1)               # -1 = 아직 안 감
    dist[start] = 0
    q = deque([start])
    while q:
        x = q.popleft()
        for y in graph[x]:
            if dist[y] == -1:
                dist[y] = dist[x] + 1
                q.append(y)
    return dist
```

## DFS 틀 (한 방향으로 끝까지 갔다가 돌아오기)

스택으로 쓰면 재귀 깊이 걱정이 없다.

```python
def dfs(start):
    seen = [False] * (n + 1)
    st = [start]
    while st:
        x = st.pop()
        if seen[x]:
            continue
        seen[x] = True
        for y in graph[x]:
            if not seen[y]:
                st.append(y)
    return seen
```

## 격자(바둑판)에서 탐색

격자 문제는 그래프를 따로 안 만들고, 상하좌우를 직접 본다.

```python
dr = (-1, 1, 0, 0)
dc = (0, 0, -1, 1)

def bfs(sr, sc):
    q = deque([(sr, sc)])
    visited[sr][sc] = True
    while q:
        r, c = q.popleft()
        for k in range(4):
            nr, nc = r + dr[k], c + dc[k]
            if 0 <= nr < N and 0 <= nc < M and not visited[nr][nc] and grid[nr][nc] == 1:
                visited[nr][nc] = True
                q.append((nr, nc))
```

**덩어리 개수 세기**(2667, 1012): 모든 칸을 돌면서, 아직 안 간 땅을 만나면 `count += 1` 하고 거기서 BFS.

**여러 곳에서 동시에 퍼지기**(토마토 7576): 시작점을 전부 큐에 넣고 한 번에 BFS.

## 함정

- 범위 검사(`0 <= nr < N`)를 먼저 한다. 파이썬은 `arr[-1]`이 에러 없이 맨 끝을 읽어서 조용히 틀린다.
- `visited`를 **큐에 넣을 때** 표시한다. 꺼낼 때 표시하면 같은 칸이 여러 번 들어가서 느려진다.
- 격자에서 `grid[r][c]`의 r은 행(세로), c는 열(가로). 입력이 "가로 M, 세로 N" 순서로 오는지 꼭 확인.
- 재귀 DFS는 격자가 크면 재귀 한도에 걸린다. 스택 DFS나 BFS로.
- 1260처럼 "번호 작은 것부터 방문"이면 `graph[x].sort()`.

## 더 깊게

제 설명으로 부족하면:

- [바킹독의 실전 알고리즘](https://blog.encrypted.gg/category/%EA%B0%95%EC%A2%8C/%EC%8B%A4%EC%A0%84%20%EC%95%8C%EA%B3%A0%EB%A6%AC%EC%A6%98)의 BFS·DFS·그래프 편 (한국어 강좌. 코드는 C++이라 코드는 건너뛰고 **그림 설명만** 본다)
- [VisuAlgo](https://visualgo.net/ko) — BFS, DFS가 움직이는 그림으로
