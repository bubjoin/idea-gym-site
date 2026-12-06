# 05 누적합 · 이분 탐색 · 투 포인터

커리큘럼: 11659, 2559, 11660 / 1920, 1654, 2805 / 2003, 1806

## 누적합: 미리 더해두기

"i번째부터 j번째까지 합"을 여러 번 물으면, 매번 더하지 말고 미리 더해둔다.

```python
arr = [5, 4, 3, 2, 1]
pre = [0] * (len(arr) + 1)
for i, x in enumerate(arr):
    pre[i + 1] = pre[i] + x          # pre[k] = 앞에서 k개의 합
# arr의 i번째~j번째 합 (1번부터 센다면)
s = pre[j] - pre[i - 1]

from itertools import accumulate
pre = [0] + list(accumulate(arr))    # 같은 것, 한 줄
```

2차원(11660)은 `pre[i][j] = 위 + 왼쪽 - 왼쪽위 + 자기자신`.

## 이분 탐색: 수직선 반 나누기

### 정렬된 리스트에서 찾기 (1920)

```python
from bisect import bisect_left, bisect_right
arr.sort()
i = bisect_left(arr, x)              # x가 들어갈 가장 왼쪽 자리
found = i < len(arr) and arr[i] == x
bisect_right(arr, x) - bisect_left(arr, x)   # x의 개수 (10816)
```

### 답을 이분 탐색 (1654, 2805)

"길이를 L로 정하면 조건을 만족하나?"를 쉽게 확인할 수 있으면, L을 반씩 좁혀간다.

```python
def ok(L):                           # L로 자르면 k개 이상 나오나?
    return sum(x // L for x in cables) >= k

lo, hi = 1, max(cables)
ans = 0
while lo <= hi:
    mid = (lo + hi) // 2
    if ok(mid):
        ans = mid                    # 되면 기록하고 더 크게
        lo = mid + 1
    else:
        hi = mid - 1                 # 안 되면 더 작게
```

이 틀 하나로 "가능한 최댓값/최솟값" 문제 대부분을 푼다.

## 투 포인터: 두 손가락

연속된 구간의 합을 구할 때, 시작(left)과 끝(right) 두 손가락을 오른쪽으로만 움직인다.

```python
left = total = count = 0
for right in range(n):
    total += arr[right]              # 오른손 한 칸 늘리기
    while total > m:                 # 넘치면 왼손을 당긴다
        total -= arr[left]
        left += 1
    if total == m:
        count += 1
```

## 함정

- 누적합 배열은 길이를 하나 더(`n + 1`) 만들고 `pre[0] = 0`으로 두면 경계 처리가 편하다.
- 이분 탐색에서 `lo`를 0부터 시작하면 `x // 0`으로 에러 날 수 있다(1654).
- `while lo <= hi`와 `lo = mid + 1`, `hi = mid - 1`을 한 세트로 외운다. 섞어 쓰면 무한 루프.

## 더 깊게

제 설명으로 부족하면:

- [바킹독의 실전 알고리즘](https://blog.encrypted.gg/category/%EA%B0%95%EC%A2%8C/%EC%8B%A4%EC%A0%84%20%EC%95%8C%EA%B3%A0%EB%A6%AC%EC%A6%98)의 이분탐색·투 포인터 편 (한국어 강좌. 코드는 C++이라 코드는 건너뛰고 **그림 설명만** 본다)
- [파이썬 공식 문서: bisect](https://docs.python.org/ko/3/library/bisect.html)
