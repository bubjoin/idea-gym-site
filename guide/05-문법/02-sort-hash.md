# 02 정렬 · 해시(set, dict)

커리큘럼: 2750, 11650, 1181, 10814, 18870 / 10815, 1764, 1620

## 정렬

```python
arr.sort()                         # 제자리 정렬 (반환값 None!)
b = sorted(arr)                    # 정렬된 새 리스트
sorted(arr, reverse=True)          # 내림차순

# 기준 정하기: key에 "무엇으로 비교할지"를 준다
words.sort(key=len)                                # 길이순
words.sort(key=lambda w: (len(w), w))              # 길이순, 같으면 사전순 (1181)
people.sort(key=lambda p: p[0])                    # 나이로만 (10814)
pts.sort(key=lambda p: (p[0], p[1]))               # x, 같으면 y (11650)
pts.sort(key=lambda p: (-p[0], p[1]))              # x 내림차순, y 오름차순
```

튜플은 첫 칸부터 차례로 비교된다. 그래서 `(len(w), w)`가 "길이 먼저, 같으면 글자"가 된다.

`sort`는 **안정 정렬**이다. 기준이 같으면 원래 순서가 유지된다. 10814 나이순 정렬은 이것 덕분에 나이만 기준으로 줘도 된다.

## set: "있나 없나"를 빠르게

```python
s = set(arr)            # 중복 제거
x in s                  # O(1). 리스트의 x in arr는 O(N)이라 느리다!
s.add(5); s.discard(5)
a & b, a | b, a - b     # 교집합, 합집합, 차집합 (1764 듣보잡)
```

## dict: "이름 → 값" 사전

```python
d = {}
d["apple"] = 3
d.get("banana", 0)      # 없으면 0
"apple" in d
for k, v in d.items():
    pass

# 이름 → 번호, 번호 → 이름 양쪽 다 필요하면 dict 두 개 (1620)
name_to_id = {name: i for i, name in enumerate(names, 1)}
```

## 세기 도구

```python
from collections import Counter, defaultdict
Counter([1, 2, 2, 3])            # {2: 2, 1: 1, 3: 1}
g = defaultdict(list)            # 없는 키에 자동으로 빈 리스트
g["a"].append(1)
```

## 좌표 압축 (18870)

"값 대신 몇 번째로 작은지"로 바꾸기. 정렬 + 해시의 조합.

```python
uniq = sorted(set(arr))
rank = {v: i for i, v in enumerate(uniq)}
print(*[rank[v] for v in arr])
```

## 반으로 나눠 만나기 (7453)

네 개를 한 번에 고르면 N⁴. 둘 + 둘로 나누면 N² + N².

```python
from collections import Counter
ab = Counter(a + b for a in A for b in B)     # 앞 두 개의 합
ans = sum(ab[-(c + d)] for c in C for d in D) # 뒤 두 개와 합이 0이 되는 짝
```

## 함정

- 없는 키를 `d[k]`로 꺼내면 `KeyError`. `d.get(k, 0)`이나 `defaultdict`.
- 리스트는 dict 키나 set 원소가 될 수 없다. `tuple`로 바꾼다.
- dict/set을 돌면서 크기를 바꾸면 에러. `list(d)`로 복사해서 돈다.
- 숫자를 문자열인 채로 정렬하면 `"10"`이 `"9"`보다 앞에 온다.
- `arr = arr.sort()`라고 쓰면 arr이 None이 된다.
- 리스트에서 `in`을 반복문 안에서 쓰면 시간초과. 먼저 `set`으로 바꾼다.
- set은 순서가 없다. 출력 순서가 중요하면 `sorted(s)`.

## 더 깊게

제 설명으로 부족하면:

- [바킹독의 실전 알고리즘](https://blog.encrypted.gg/category/%EA%B0%95%EC%A2%8C/%EC%8B%A4%EC%A0%84%20%EC%95%8C%EA%B3%A0%EB%A6%AC%EC%A6%98)의 정렬·해시 편 (한국어 강좌. 코드는 C++이라 코드는 건너뛰고 **그림 설명만** 본다)
- [파이썬 공식 문서: 정렬 HOW TO](https://docs.python.org/ko/3/howto/sorting.html)
