# 01 문자열 · 수학

커리큘럼: 1157 단어 공부, 2609, 1978, 1929, 11050, 11051, 5525

## 문자열

```python
s = "Mississipi"
s.upper(), s.lower()          # 'MISSISSIPI', 'mississipi'
s[0], s[-1], s[1:4]           # 첫 글자, 마지막 글자, 1~3번 글자
s[::-1]                       # 뒤집기
len(s)
s.count("ss")                 # 겹치지 않게 센다: 2
"a,b,c".split(",")            # ['a', 'b', 'c']
"".join(["a", "b"])           # 'ab'
ord("A"), chr(65)             # 65, 'A'   글자 ↔ 숫자
s.isdigit(), s.isalpha()

for i, ch in enumerate(s):    # 위치와 글자를 같이
    pass
```

글자 세기는 [02 정렬 · 해시](02-sort-hash.md)의 `Counter`가 제일 편하다.

```python
from collections import Counter
cnt = Counter("mississipi".upper())
cnt.most_common(2)            # [('I', 4), ('S', 4)]
```

## 수학

```python
7 // 2, 7 % 2                 # 3, 1   몫과 나머지
-7 // 2                       # -4 (아래로 내림! C++과 다름)
2 ** 10                       # 1024
pow(2, 100, 1_000_000_007)    # 2^100을 1e9+7로 나눈 나머지 (빠름)
abs(-3), max(1, 5), min(arr)

import math
math.gcd(12, 18)              # 6  최대공약수
math.lcm(12, 18)              # 36 최소공배수 (파이썬 3.9+)
math.comb(5, 2)               # 10 조합 5C2
math.isqrt(17)                # 4  정수 제곱근
```

### 소수 판별

```python
def is_prime(x):
    if x < 2:
        return False
    i = 2
    while i * i <= x:         # 제곱근까지만 보면 된다
        if x % i == 0:
            return False
        i += 1
    return True
```

### 에라토스테네스의 체 (범위 안 소수를 한꺼번에)

```python
N = 1_000_000
is_p = [True] * (N + 1)
is_p[0] = is_p[1] = False
for i in range(2, int(N ** 0.5) + 1):
    if is_p[i]:
        for j in range(i * i, N + 1, i):
            is_p[j] = False
```

### 모듈러 ("답을 10007로 나눈 나머지를 출력")

중간 계산마다 `% MOD`를 붙인다. 덧셈·곱셈은 그때그때 나눠도 답이 같다.

```python
MOD = 10007
dp[i] = (dp[i - 1] + dp[i - 2]) % MOD
```

### 빠른 거듭제곱 (1629)

a^b에서 b가 매우 크면 하나씩 곱할 수 없다. 반으로 쪼갠다: a^b = (a^(b/2))².

```python
def power(a, b, m):
    if b == 0:
        return 1
    half = power(a, b // 2, m)
    if b % 2 == 0:
        return half * half % m
    return half * half * a % m
# 파이썬 내장: pow(a, b, m)  — 같은 일을 한다
```

### 나머지 세계의 나눗셈 (13172, 11401)

"나머지로 출력하라"는 문제에서 나눗셈은 그냥 할 수 없다. 대신 **역원을 곱한다.** 나누는 수 MOD가 소수(1,000,000,007 같은)일 때:

```python
MOD = 1_000_000_007
inv_b = pow(b, MOD - 2, MOD)     # b의 역원 (페르마의 소정리)
a_div_b = a * inv_b % MOD        # a ÷ b 를 나머지 세계에서
```

## 함정

- 문자열은 한 글자만 고칠 수 없다. `list(s)`로 바꿔서 고친 뒤 `"".join`.
- 반복문에서 `s += c`는 느리다. 리스트에 모았다가 `join`.
- `"10" < "9"`는 참이다(글자끼리 비교). 숫자로 비교하려면 `int()`.
- `round(2.5)`는 2다(짝수 쪽으로 반올림).
- `/`는 실수 나눗셈(`7/2 == 3.5`). 정수가 필요하면 `//`.
- 큰 수의 제곱근은 `int(x ** 0.5)` 대신 `math.isqrt(x)` (실수 오차).
- 파이썬 정수는 크기 제한이 없어서 편하지만, 매우 큰 수끼리 곱하면 느려진다. 모듈러 문제는 중간에 꼭 나눈다.

## 더 깊게

제 설명으로 부족하면:

- [바킹독의 실전 알고리즘](https://blog.encrypted.gg/category/%EA%B0%95%EC%A2%8C/%EC%8B%A4%EC%A0%84%20%EC%95%8C%EA%B3%A0%EB%A6%AC%EC%A6%98)의 수학 편 (한국어 강좌. 코드는 C++이라 코드는 건너뛰고 **그림 설명만** 본다)
- [Project Euler](https://projecteuler.net/archives) — 수학 감각 문제 모음
