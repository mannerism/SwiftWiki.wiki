### Binary Search란?

---

배열에서 요소를 빠르게 찾는 알고리즘 방법 중에 하나입니다.

`Binary` 라는 영어 단어 뜻처럼 정렬된 데이터를 계속해서 중앙값을 기준으로 이분화하고 탐색하는 방법입니다.

### Divide and Conquer (분할하고 정복하기)

---

예를 들어 찾고자하는 숫자가 3이라면, MidIndex 값을 찾아 해당 숫자가

3보다 크면 왼쪽으로 작으면 오른쪽으로 이분화하여 찾는 방법입니다.

그렇기 때문에 바이너리 서치를 사용하려면 **무조건 정렬되어 있어야**합니다.

<img width="736" alt="스크린샷 2021-02-04 오전 11 09 24" src="https://user-images.githubusercontent.com/62836016/106851429-93f30800-66f9-11eb-942e-9593cd73730b.png">

### Binary Search 코드

---

```swift
// #1
func binarySearch<T: Comparable>(
_ a: [T], 
key: T, 
range: Range<Int>
) -> Int? {
    // #2
    if range.lowerBound >= range.upperBound {
        return nil
    // If we get here, then the search key is not present in the array.
    } else {
	// #3
        // Calculate where to split the array.
        let midIndex = range.lowerBound + (range.upperBound - range.lowerBound) / 2 
				
	// #4
        // Is the search key in the left half?
        if a[midIndex] > key {
            return binarySearch(a, key: key, range: range.lowerBound ..< midIndex)
				
	// #5
        // Is the search key in the right half?
        } else if a[midIndex] < key {
            return binarySearch(a, key: key, range: midIndex + 1 ..< range.upperBound)

	// #6
        // If we get here, then we've found the search key!
        } else {
            return midIndex
        }
    }
}
```

#1

```swift
func binarySearch<T: Comparable>(
_ a: [T], 
key: T, 
range: Range<Int>
) -> Int? {
```

가장 첫 번째부터 살펴보겠습니다.

제네릭 타입으로 쓰인 binarySearch function을 볼 수 있습니다.

.

**제네릭 타입이란?**

저장되는 타입에 제한이 없는 것을 말합니다.

```swift
// 변수 선언식
var genericInt: Array<Int>
var genericDouble: Array<Double>

// 함수 선언식
func 함수명<T>() { ... }
```

.  

.  

이 때 수치 비교가 가능한 `Comparable`한 타입만 받아오네요!

```swift
func binarySearch<T: Comparable>(
_ a: [T], 
key: T, 
range: Range<Int>
) -> Int? {
```

1) **_ a: [T] → a 에는 배열**이, 2) **key → 찾고자 하는 수**, 3) **range → 범위**

위 3가지 사항을 받아 Int 타입으로 반환합니다.

하지만 값이 들어있을 지 없을 지 모르므로 옵셔널로 반환합니다.

.  

.  

#2

```swift
// If we get here, then the search key is not present in the array.
if range.lowerBound >= range.upperBound {
        return nil   
}
```

만일 lowerBound가 upperBound보다 크거나 같을 때 nil을 리턴합니다.

즉, 이 if문이 참일 경우 찾고자 하는 key가 배열에 없다는 것을 의미합니다.

.  

.  

#3

```swift
// Calculate where to split the array.
let midIndex = range.lowerBound + (range.upperBound - range.lowerBound) / 2 
```

앞서 설명드렸듯 바이너리 서치는 중간 Index값을 기준으로 이분할하여 찾는 검색법입니다.

midIndex를 구하는 방법은 가장 낮은 인덱스 + (가장 높은 인덱스 - 가장 낮은 인덱스) / 2 입니다.

.

```swift
let numbers = [2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67]
binarySearch(numbers, key: 2, range: 0 ..< numbers.count)
```

만약 numbers 숫자 배열 안에서 2을 찾는다고 가정해봅시다.

가장 낮은 인덱스 번호는 0, 가장 높은 인덱스 번호는 18입니다.

위에서 mid index 구하는 식에 대입하면 0 + ( 18 - 0 ) / 2 가 됩니다.

최종적으로 중간 값은 `9`가 됩니다.

중간 값은 numbers[9] =  `29` 가 됩니다. 조금 이해가 되시나요?

.  

.  

#4

다시 돌아가서 코드를 살펴보겠습니다.

```swift
// Is the search key in the left half?
if a[midIndex] > key {
  return binarySearch(a, key: key, range: range.lowerBound ..< midIndex)
}
```

만일 a[중간 인덱스]의 값이 찾고자하는 Key 값보다 큰 경우에 { } 안 코드를 리턴합니다.

binarySearch(numbers, key: 2, range: 가장 낮은 인덱스부터 중간 인덱스 미만까지)

.  

즉, key값이 중간 인덱스보다 작을 경우, 왼쪽으로 또 한 번 탐색합니다.

let numbers = [2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67] 에서

중간 인덱스의 값이 `29`, 찾고자하는 키는 `2` 이기 때문에 해당 If문이 참이 되어 `return`을 실행합니다.

`return binarySearch(numbers, key: 2, range: 0..< 9)`

실제로 범위는 0 ~ 8 까지 진행될 것이고, 뒤에 값들은 필요없게 됩니다.

numbers = [2, 3, 5, 7, 11, 13, 17, 19, 23, X, X, X, X, X, X, X, X, X, X]

.  

여기서 다시 자기 자신(함수)을 호출하여 #3과 #4를 반복합니다.

midIndex = 0 + (8 - 0) / 2   → midIndex = 4

numbers[4] = 11

`11`은 `2`보다 크기 때문에 왼쪽으로 다시 한 번 더 함수를 실행해줍니다.

numbers = [2, 3, 5, 7, X, X, X, X, X, X, X, X, X, X, X, X, X, X, X]

`return binarySearch(numbers, key: 2, range: 0..< 4)`

.  

midIndex = 0 + (3 - 0) / 2   → midIndex = 1.5 이기 때문에 Int형으로 변환하면 `1`입니다.  

numbers[1] = 3 이고 다시 한 번 이 함수를 호출하게 됩니다.

numbers = [2, X, X, X, X, X, X, X, X, X, X, X, X, X, X, X, X, X, X]

`return binarySearch(numbers, key: 2, range: 0..< 1)`

.  

mid Index = 0 + ( 0-0 ) / 2 → `0`이 됩니다.

우리가 찾는 key값인 2와 numbers[0]의 값이 같으니

해당 if문을 빠져나와 #6에 도달하게 됩니다.

.  

.  

#5

```swift
else if a[midIndex] < key {
  return binarySearch(a, key: key, range: midIndex + 1 ..< range.upperBound)
}
```

#4가 false라면 #5를 실행시킵니다.

a[중간 인덱스]의 값이 찾고자하는 key보다 작을 경우, `return`을 실행합니다.

이것도 위에 numbers 배열로 예를 들어보겠습니다.

자, 숫자 `67`를 찾는다고 가정해봅시다.

let numbers = [2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67]
binarySearch(numbers, key: 67, range: 0 ..< numbers.count)

.  

아까 중간 인덱스는 `9`, numbers[9]의 값이 `29` 였습니다.

이 때 찾고자하는 key 값이 더 크기 때문에 찾아야 하는 범위는 midIndex + 1 부터 19까지 입니다.

`return binarySearch(a, key: key, range: midIndex + 1 ..< range.upperBound)`

.  

즉, `binarySearch(numbers, 67, range: 10..< 19)`이 됩니다.

numbers = [X, X, X, X, X, X, X, X, X, X, 31, 37, 41, 43, 47, 53, 59, 61, 67]

또 찾고자하는 key 값이 더 크기 때문에 찾아야 하는 범위는 현재 midIndex + 1 부터 19까지 입니다.

midIndex = 10 + (19 - 10) / 2 → `14`가 됩니다.

numbers[14] = 47이니 key값이 더 큽니다.

.  

다시 자기 자신의 함수를 호출하여

numbers = [X, X, X, X, X, X, X, X, X, X, X, X, X, X, X, 53, 59, 61, 67]

.  

`binarySearch(numbers, 67, range: 15..< 19)`

midIndex = 15 + (19 - 15) / 2 → `17` 이 됩니다.

numbers[17] = 61 입니다.

.  

위 과정을 한 번 더 하면 `67`을 찾을 수 있습니다.

`binarySearch(numbers, 67, range: 18..< 19)`

midIndex = 18 + (19 - 18) / 2 → `18`

numbers = [X, X, X, X, X, X, X, X, X, X, X, X, X, X, X, X, X, X, 67]

.  

.  

#6

```swift
else {
	return midIndex
}
```

키를 찾았을 경우 midIndex를 리턴합니다.

.  

그렇다면 다시 #2로 넘어가서 키를 찾을 수 없는 상황을 보도록 하겠습니다.

```swift
if range.lowerBound >= range.upperBound {
  return nil
} 
```

.  

배열 numbers에서 숫자 `42`를 찾는다고 가정해보겠습니다.

let numbers = [2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67]
binarySearch(numbers, key: 42, range: 0 ..< numbers.count)

처음의 중간 인덱스는 같으니 생략하도록 하겠습니다.

.  

numbers[9] = 29, 찾으려고 하는 키가 `42`.. #5를 실행합니다.

 numbers = [X, X, X, X, X, X, X, X, X, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67]

`range: midIndex + 1 ..< range.upperBound)` 

.  

`binarySearch(numbers, 42, range: 10..< 19)`

numbers = [X, X, X, X, X, X, X, X, X, X, 31, 37, 41, 43, 47, 53, 59, 61, 67]

midIndex = 10 + (19 - 10) / 2 = `14`

.  

numbers[14] = 47, 찾으려고 하는 키가 `42`..  #4를 실행합니다.

numbers = [X, X, X, X, X, X, X, X, X, X, 31, 37, 41, 43, 47, X, X, X, X]

.  

`binarySearch(numbers, 42, range: 10..< 14)`

midIndex = 10 + (14 - 10) / 2 = `12`

numbers = [X, X, X, X, X, X, X, X, X, X, 31, 37, 41, 43, X, X, X, X, X]

.  

numbers[12] = 41, 찾으려고 하는 키가 `42` 이므로 #5를 실행합니다.

`binarySearch(numbers, 42, range: 13..< 14)`

midIndex = 13 + (14 - 13) / 2 = `13`

numbers = [X, X, X, X, X, X, X, X, X, X, X, X, 41, 43, X, X, X, X, X]

.  

`binarySearch(numbers, 42, range: 13..< 13)`

이 때, lowerBound가 upperBound 와 일치하므로 nil을 반환합니다.

```swift
if range.lowerBound >= range.upperBound {
	return nil
} 
```