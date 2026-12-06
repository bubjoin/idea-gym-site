# 04 재귀 · 완전탐색 · 백트래킹 · 분할정복

커리큘럼: 10872, 10870, 2798, 2309, 7568, 1436 / 15649, 15650, 9663 / 2630, 1780

## 재귀: 함수가 자기 자신을 부른다

반드시 **멈추는 조건**부터 쓴다.

```python
def fact(n):
    if n <= 1:           # 멈추는 조건
        return 1
    return n * fact(n - 1)

import sys
sys.setrecursionlimit(10**6)   # 재귀가 1000번 넘게 깊어지면 필요
```

## 완전탐색: 모든 경우를 다 본다

반복문으로 직접:

```python
# 카드 3장 고르기 (2798 블랙잭)
best = 0
for i in range(n):
    for j in range(i + 1, n):
        for k in range(j + 1, n):
            s = a[i] + a[j] + a[k]
            if s <= m:
                best = max(best, s)
```

`itertools`로 짧게:

```python
from itertools import combinations, permutations, product
list(combinations([1, 2, 3], 2))   # [(1,2),(1,3),(2,3)]       순서 상관없이 고르기
list(permutations([1, 2, 3], 2))   # (1,2),(1,3),(2,1),...      순서 있게 고르기
list(product([0, 1], repeat=3))    # (0,0,0)~(1,1,1)            중복 허용 모든 조합

for a, b, c in combinations(cards, 3):
    pass
```

경우의 수가 얼마나 되는지 먼저 계산한다. 1억이 넘으면 다른 방법이 필요하다.

## 백트래킹: 가지를 뻗다가 안 되면 돌아온다

N과 M(15649)의 틀. 이 모양을 외워두면 백트래킹 문제 대부분이 여기서 출발한다.

```python
n, m = 4, 2
picked = []
used = [False] * (n + 1)

def go():
    if len(picked) == m:          # 다 골랐으면 출력하고 돌아간다
        print(*picked)
        return
    for x in range(1, n + 1):
        if used[x]:
            continue
        used[x] = True; picked.append(x)     # 고르고
        go()                                 # 더 들어가고
        used[x] = False; picked.pop()        # 되돌린다 ← 이게 "백"트래킹
go()
```

N과 M (2)처럼 "오름차순만"이면 `go(start)`로 시작 위치를 넘겨서 `range(start, n + 1)`.

## 분할정복: 쪼개서 각자 풀고 합친다

색종이 만들기(2630): 전부 같은 색이면 세고 끝, 아니면 4등분해서 각각 다시.

```python
def solve(r, c, size):
    color = grid[r][c]
    if all(grid[i][j] == color for i in range(r, r + size) for j in range(c, c + size)):
        cnt[color] += 1
        return
    h = size // 2
    for dr, dc in ((0, 0), (0, h), (h, 0), (h, h)):
        solve(r + dr, c + dc, h)
```

## 함정

- 재귀 깊이 제한(기본 1000)에 걸리면 `RecursionError`. `setrecursionlimit`을 올리되, 너무 깊으면 메모리 초과가 날 수 있다.
- 백트래킹에서 "되돌리기"를 빼먹으면 이상한 답이 나온다. 넣은 만큼 꼭 뺀다.
- `picked`를 그대로 결과 리스트에 `append`하면 나중에 바뀐다. 저장하려면 `picked[:]`로 복사.

## 더 깊게

제 설명으로 부족하면:

- [바킹독의 실전 알고리즘](https://blog.encrypted.gg/category/%EA%B0%95%EC%A2%8C/%EC%8B%A4%EC%A0%84%20%EC%95%8C%EA%B3%A0%EB%A6%AC%EC%A6%98)의 재귀·백트래킹 편 (한국어 강좌. 코드는 C++이라 코드는 건너뛰고 **그림 설명만** 본다)
- [파이썬 공식 문서: itertools](https://docs.python.org/ko/3/library/itertools.html) — permutations, combinations, product
