# 03 스택 · 큐 · 덱 · 힙

커리큘럼: 10828, 9012, 4949, 1874 / 10845, 2164, 1966, 10866, 11866 / 11279, 1927

## 스택: 접시 쌓기 (마지막에 넣은 게 먼저 나온다)

그냥 리스트를 쓴다.

```python
st = []
st.append(3)      # 넣기
st[-1]            # 맨 위 보기
st.pop()          # 맨 위 꺼내기
if st:            # 비었는지 확인 (빈 리스트는 False)
    pass
```

괄호 짝 맞추기(9012)는 스택의 대표 문제: 여는 괄호는 넣고, 닫는 괄호가 오면 꺼내서 짝을 본다.

## 큐: 줄서기 (먼저 온 게 먼저 나간다)

**리스트의 `pop(0)`은 느리다.** 큐는 꼭 `deque`.

```python
from collections import deque
q = deque()
q.append(1)       # 뒤에 넣기
q.popleft()       # 앞에서 꺼내기  O(1)
q.appendleft(0)   # 앞에 넣기 (덱)
q.pop()           # 뒤에서 꺼내기 (덱)
q[0], q[-1]       # 앞, 뒤 보기
q.rotate(-1)      # 왼쪽으로 한 칸 돌리기 (맨 앞이 맨 뒤로)
```

카드2(2164): `popleft()`로 버리고, 다음 것을 `popleft()`해서 `append()`. 이걸 하나 남을 때까지.

## 힙: 가장 작은 것부터 꺼내기

```python
import heapq
h = []
heapq.heappush(h, 5)
heapq.heappush(h, 1)
heapq.heappop(h)        # 1 (가장 작은 것)
h[0]                    # 꺼내지 않고 가장 작은 것 보기
heapq.heapify(arr)      # 리스트를 힙으로 (O(N))
```

**최대 힙**은 따로 없다. 음수로 넣고 음수로 꺼낸다.

```python
heapq.heappush(h, -x)
-heapq.heappop(h)
```

여러 값을 함께 넣으려면 튜플: `heapq.heappush(h, (거리, 노드))` → 첫 칸 기준으로 정렬된다. 다익스트라에서 그대로 쓴다.

## 단조 스택 (2812, 6549)

스택 안을 항상 **커지는 순서(또는 작아지는 순서)**로 유지한다. 새 값이 그 순서를 깨면, 깨지 않을 때까지 꺼낸다. 꺼내는 순간이 "이 값보다 큰(작은) 첫 값을 만난 순간"이다.

```python
# 각 수의 오른쪽에서 처음 만나는 더 큰 수 (없으면 -1)
ans = [-1] * n
st = []                         # 아직 답을 못 찾은 위치들
for i, x in enumerate(arr):
    while st and arr[st[-1]] < x:
        ans[st.pop()] = x       # 꺼내는 순간 답이 정해진다
    st.append(i)
```

크게 만들기(2812): 숫자를 앞에서부터 보며, 지금 숫자가 스택 맨 위보다 크면 (지울 개수가 남는 동안) 꺼낸다.

## 함정

- `heap[0]`만 가장 작은 값이고, 나머지는 정렬된 상태가 아니다.
- 최대 힙에서 `-`를 붙여 넣고 꺼낼 때 떼는 걸 자주 잊는다.
- 큐를 리스트 `pop(0)`으로 만들면 N이 크면 시간초과.
- 빈 스택/큐/힙에서 꺼내면 에러. 꺼내기 전에 `if st:`.
- 10828처럼 명령이 많은 문제는 입출력이 병목. [00 입출력](00-io.md)의 빠른 입력과 모아서 출력을 쓴다.

## 더 깊게

제 설명으로 부족하면:

- [바킹독의 실전 알고리즘](https://blog.encrypted.gg/category/%EA%B0%95%EC%A2%8C/%EC%8B%A4%EC%A0%84%20%EC%95%8C%EA%B3%A0%EB%A6%AC%EC%A6%98)의 스택·큐·덱·우선순위 큐 편 (한국어 강좌. 코드는 C++이라 코드는 건너뛰고 **그림 설명만** 본다)
- [파이썬 공식 문서: deque](https://docs.python.org/ko/3/library/collections.html#collections.deque), [heapq](https://docs.python.org/ko/3/library/heapq.html)
