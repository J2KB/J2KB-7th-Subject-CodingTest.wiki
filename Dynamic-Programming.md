# Dynamic Programming의 조건
## 1. 최적 부분 구조 (Optimal Substructure)
- 부분 문제들의 최적의 답을 이용해서 기존 문제의 최적의 답을 구할 수 있다는 것
- 최단거리 예시
![최단거리](https://user-images.githubusercontent.com/71240296/186560937-aa062e74-4482-4957-a9a2-dee9d6adb141.jpg)
- 서울에서 F, G, H로 가는 최단거리를 구하고 각각에서 부산까지의 거리를 더해서 나온 최종 거리중에 제일 짧은것을 선택
- 서울 - 부산 까지의 최단 거리를 구하기 위해 F, G, H까지의 최단 거리를 구해서 이용 즉, 부분 문제의 최적의 답을 이용해서 구하고자 하는 문제의 답을 구한다.
## 2. 중복되는 부분 문제 (Overlapping Subproblems)
![fib1](https://user-images.githubusercontent.com/71240296/186562455-7f8d5420-8493-45ed-80fb-7b07f6af7910.jpg)

&rarr; 피보나치 수열에서 fib(5)를 구하기 위해서는 fib(4) 와 fib(3)을 알아야 함  
&rarr; fib(4)는 다시 fib(3)과 fib(2)로 나눠지고 여기서 fib(3) 연산이 왼쪽과 오른쪽에서 중복

> **이러한 연산 과정에서 중복되는 부분 문제들이 생기는데 중복되는 부분 문제를 계속 연산하는 것은 비효율적이다.**  
> &rarr; **어떤 문제가 최적 부분 구조를 가지고 있고 중복되는 부분 문제를 가지고 있다면 Dynamic Programming으로 문제를 해결할 수 있음**
# Dynamic Programming 구현 방법
## 1. Memoization
- 중복되는 계산은 한 번만 계산 후 메모해두고 연산 결과를 가져오는 방식
![fibo](https://user-images.githubusercontent.com/71240296/186575540-6407a6f5-04f8-4cd2-9c18-6d98d0b88304.jpg)
![Untitled](https://user-images.githubusercontent.com/71240296/186576241-631a41aa-0c54-4633-96f2-cdb3cd56e3ec.png)

피보나치 수열에서 빨간색 원으로 표시한 fib(2), fib(3), fib(4)는 중복되는 계산이다. 따라서 한번 계산을 하고 나서 계산 결과를 cache에 저장하여 꺼내 쓰는 방식을 사용하면 불필요한 연산을 줄일 수 있다.
- 하향식 접근 (Top-down Approach)
### 메모이제이션 구현 패턴
1. 항상 기저(기본) 사례를 먼저 처리한다. (위에서는 fib(1)과 fib(2)가 기저사례!) 그렇지 않으면 Cache의 범위를 벗어나는 등의 오류가 있을 수 있음
2. 함수의 반환값이 항상 0 이상이라는 점을 고려하여 Cache[]를 모두 -1로 초기화 한다. 그렇게 하면 -1인 값은 계산된 값이 아니라는 것을 판단할 수 있다 → 함수의 반환값이 음수가 될 수 있으면 못씀
### 시간 복잡도 분석
(존재하는 부분 문제의 수) * (한 부분 문제를 풀 때 필요한 반복문의 수행 수)
## 2. Tabulation
- 상향식 접근 (Bottom-up Approach)
- fib(1) → fib(2) → fib(3) → fib(4) → fib(5) → fib(6) 이렇게 아래에서 위로 올라가는 방식

|**n**|1|2|3|4|5|6|
|------|---|---|---|---|---|---|
|**fib(x)**|1|1|2|3|5|8|

- Meomoization을 활용한 코드
```python
def fib_memo(n, cache):
    if n < 3:
        cache[n] = 1
        return 1
    elif n in cache.keys():
        return cache[n]
    else:
        cache[n] = fib_memo(n - 1, cache) + fib_memo(n - 2, cache)
        return fib_memo(n-1, cache) + fib_memo(n-2, cache)

def fib(n):
    # n번째 피보나치 수를 담는 사전
    fib_cache = {}

    return fib_memo(n, fib_cache)


# 테스트
print(fib(10))
print(fib(50))
print(fib(100))
```

- Tabulation을 활용한 코드
```python
def fib_tab(n):
    fib_table = [0, 1, 1]
    for i in range(3, n+1):
        fib_table.append(fib_table[i-2] + fib_table[i-1])
    return fib_table[n]

# 테스트
print(fib_tab(10))
print(fib_tab(50))
print(fib_tab(100))
```

## 3. Memoization VS Tabulation
- 중복된 부분문제의 비효율을 제거해주는 공통점
- Meomoization 은 재귀를 이용해서 작성 ↔ Tabulation은 반복문을 이용해서 작성
- Meomoization은 재귀함수를 사용하기 때문에 스택에 너무 많은 함수가 쌓이게 되면 속도가 느려지는 과부화 현상이 일어날 수 있음 ⇒ Tabulation은 그런 위험이 없다
- Tabulation은 밑에서 부터 올라가기 때문에 중간에 필요없는 연산이 있어도 해야 하는 문제가 발생 할 수 있다.