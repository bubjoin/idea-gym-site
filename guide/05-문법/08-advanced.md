# 08 4~5바퀴 도구

커리큘럼 4~5바퀴의 모든 도구. 각 도구의 첫 문제를 풀기 전에 그 칸만 펼친다.

4바퀴에 들어갈 때 펼쳐보면 된다. 지금은 건너뛰어도 된다.

## 다익스트라: 길이가 있는 선의 최단 거리

[03](03-stack-queue-heap.md)의 힙 + [07](07-graph.md)의 그래프.

```python
import heapq
INF = float("inf")
graph = [[] for _ in range(n + 1)]       # graph[a] = [(b, 비용), ...]

def dijkstra(start):
    dist = [INF] * (n + 1)
    dist[start] = 0
    h = [(0, start)]
    while h:
        d, x = heapq.heappop(h)
        if d > dist[x]:                  # 이미 더 짧은 길로 처리됨
            continue
        for y, w in graph[x]:
            nd = d + w
            if nd < dist[y]:
                dist[y] = nd
                heapq.heappush(h, (nd, y))
    return dist
```

## 플로이드: 모든 점 쌍의 최단 거리 (점이 수백 개 이하일 때)

```python
for k in range(1, n + 1):                # k를 거쳐가면 더 짧아지나?  k가 맨 바깥!
    for i in range(1, n + 1):
        for j in range(1, n + 1):
            if d[i][k] + d[k][j] < d[i][j]:
                d[i][j] = d[i][k] + d[k][j]
```

## 유니온 파인드: 무리 합치기

```python
parent = list(range(n + 1))

def find(x):                             # x가 속한 무리의 대표
    while parent[x] != x:
        parent[x] = parent[parent[x]]    # 경로를 줄여가며 올라간다
        x = parent[x]
    return x

def union(a, b):
    a, b = find(a), find(b)
    if a != b:
        parent[b] = a
```

## 위상 정렬: 선후 관계대로 줄 세우기

```python
indeg = [0] * (n + 1)                    # 나보다 먼저 와야 하는 것의 개수
q = deque(i for i in range(1, n + 1) if indeg[i] == 0)
order = []
while q:
    x = q.popleft(); order.append(x)
    for y in graph[x]:
        indeg[y] -= 1
        if indeg[y] == 0:
            q.append(y)
```

## MST (크루스칼): 가장 싸게 전부 잇기

선을 비용순으로 정렬하고, 유니온 파인드로 "이미 이어졌으면 건너뛰기".

```python
edges.sort(key=lambda e: e[2])
total = 0
for a, b, w in edges:
    if find(a) != find(b):
        union(a, b); total += w
```

## 비트마스크: 켜짐/꺼짐 묶음

```python
mask | (1 << i)      # i번 켜기
mask & ~(1 << i)     # i번 끄기
mask & (1 << i)      # i번 켜져 있나
mask ^ (1 << i)      # i번 뒤집기
bin(mask).count("1") # 켜진 개수
```

## 배낭 DP (12865)

```python
dp = [0] * (K + 1)                       # dp[w] = 무게 w까지 넣었을 때 최대 가치
for weight, value in items:
    for w in range(K, weight - 1, -1):   # 거꾸로 돌아야 한 물건을 두 번 안 넣는다
        dp[w] = max(dp[w], dp[w - weight] + value)
```

## 트리 기초와 지름 (11725, 1167)

트리 = 사이클 없는 점과 선. [07](07-graph.md)의 BFS 그대로 쓴다.

```python
# 부모 찾기: 1번에서 BFS하면서 "나를 처음 발견한 점"이 부모
parent = [0] * (n + 1)
parent[1] = -1
q = deque([1])
while q:
    x = q.popleft()
    for y in graph[x]:
        if parent[y] == 0:
            parent[y] = x
            q.append(y)
```

**지름**(가장 먼 두 점의 거리): 아무 점에서 가장 먼 점 A를 찾고, A에서 다시 가장 먼 점까지의 거리. BFS(가중치 있으면 거리 더하기) 두 번.

## LCS: 두 문자열의 가장 긴 공통 부분 수열 (9251)

```python
a, b = "ACAYKP", "CAPCAK"
dp = [[0] * (len(b) + 1) for _ in range(len(a) + 1)]
for i in range(1, len(a) + 1):
    for j in range(1, len(b) + 1):
        if a[i - 1] == b[j - 1]:
            dp[i][j] = dp[i - 1][j - 1] + 1          # 같으면 대각선 + 1
        else:
            dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])  # 다르면 위·왼쪽 중 큰 것
print(dp[-1][-1])   # 4
```

## LCA: 두 점의 가장 가까운 공통 조상 (11437)

BFS로 각 점의 부모와 깊이를 구해두고, 깊은 쪽을 같은 깊이까지 올린 뒤 둘이 만날 때까지 같이 올린다.

```python
def lca(a, b):
    while depth[a] > depth[b]: a = parent[a]
    while depth[b] > depth[a]: b = parent[b]
    while a != b:
        a, b = parent[a], parent[b]
    return a
```

점이 많고 질문도 많으면 느려서, 2^k칸씩 뛰는 표(희소 배열)로 빠르게 한다(LCA 2, 플래티넘). 11437은 이 틀로 PyPy3면 된다.

## 세그먼트 트리: 구간 답 쪼개두기 (2042, 2357, 11505)

"구간 합을 묻는데 중간에 값이 바뀐다"면 누적합으로는 안 된다. 구간을 반씩 쪼갠 답을 미리 저장해둔다.

```python
size = 1
while size < n:
    size *= 2
tree = [0] * (2 * size)          # 잎(실제 값)은 tree[size] ~ tree[size+n-1]
for i, x in enumerate(arr):
    tree[size + i] = x
for i in range(size - 1, 0, -1):
    tree[i] = tree[2 * i] + tree[2 * i + 1]

def update(i, val):              # i번째(0부터) 값을 val로
    i += size
    tree[i] = val
    while i > 1:
        i //= 2
        tree[i] = tree[2 * i] + tree[2 * i + 1]

def query(l, r):                 # l~r(0부터, 양끝 포함) 합
    res = 0
    l += size; r += size + 1
    while l < r:
        if l & 1: res += tree[l]; l += 1
        if r & 1: r -= 1; res += tree[r]
        l //= 2; r //= 2
    return res
```

최솟값(2357)이면 `+`를 `min`으로, 0을 무한대로. 곱(11505)이면 `*`와 1, 그리고 `% MOD`.

## 외판원 순회: 비트마스크 DP (2098)

`dp[mask][i]` = 지금까지 간 도시들이 `mask`이고 지금 `i`에 있을 때, 남은 최소 비용.

```python
from functools import lru_cache
INF = float("inf")
FULL = (1 << n) - 1

@lru_cache(maxsize=None)
def go(mask, i):
    if mask == FULL:                              # 다 돌았으면 0번으로 돌아가기
        return w[i][0] if w[i][0] else INF
    best = INF
    for j in range(n):
        if not mask & (1 << j) and w[i][j]:
            best = min(best, w[i][j] + go(mask | (1 << j), j))
    return best

print(go(1, 0))                                   # 0번에서 출발
```

N이 16이면 상태가 65536×16개. 파이썬은 빠듯해서 PyPy3로 낸다. 이 문제가 C++로 넘어갈 신호가 되기도 한다.

## 함정

- 유니온은 `parent[a] = b`가 아니라 `parent[find(a)] = find(b)`.
- 다익스트라는 비용이 음수면 안 된다.
- 플로이드에서 `k` 반복문이 맨 바깥이 아니면 틀린다.
- 유니온 파인드 `find`를 재귀로 쓰면 깊이 제한에 걸릴 수 있다. 위처럼 반복문으로.
- 이 바퀴부터 파이썬 시간초과가 잦아진다. PyPy3로 먼저 내본다.

## 더 깊게

제 설명으로 부족하면:

- [바킹독의 실전 알고리즘](https://blog.encrypted.gg/category/%EA%B0%95%EC%A2%8C/%EC%8B%A4%EC%A0%84%20%EC%95%8C%EA%B3%A0%EB%A6%AC%EC%A6%98)의 트리·최단 경로·위상 정렬·MST 편 (한국어 강좌. 코드는 C++이라 코드는 건너뛰고 **그림 설명만** 본다)
- [VisuAlgo](https://visualgo.net/ko) — 다익스트라, 유니온 파인드, 세그먼트 트리 그림
- [USACO Guide](https://usaco.guide/) — (영어) 단계별 알고리즘 안내
- [cp-algorithms](https://cp-algorithms.com/) — (영어) 도구 사전
