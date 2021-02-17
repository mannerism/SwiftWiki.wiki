안녕하세요, 네로입니다 😎

오늘은 알고리즘에서 필수적으로 이해해야할 Queue에 대해 정리해보고자 합니다.

__  

Queue는 뒤에 새로운 항목을 삽입하고, 맨 앞의 항목을 제거할 수 있는데,

우선 `FIFO`라는 키워드만 이해하면 됩니다.

### First-In, First-Out  : 선입선출 → 먼저 들어온 아이템이 먼저 삭제된다.

---

왜 Queue가 필요할까요?

개발을 하다보면 객체를 추가하고, 저장하고, 삭제하는 경우가 많습니다.

이런 객체를 추가하고 삭제를 할 때 순서가 중요합니다.

이 때, Queue에서 필요로 하는 메소드가 크게 2가지가 있습니다.

1. enqueue : 리스트에 집어넣는 일 (추가)

```swift
var intQueue = Queue<Int>()
intQueue.enqueue(3)
intQueue.enqueue(4)
intQueue.enqueue(5)

print(intQueue.array) // [3, 4, 5] 가 나오는 것을 확인할 수 있다.
```

2. dequeue : 리스트에서 빼는 일 (삭제)

```swift
intQueue.dequeue() // [4, 5]
intQueue.dequeue() // [5]
intQueue.dequeue() // []
```

이렇듯 선입선출을 확인할 수 있는데

enqueue할 때는 뒤에서부터 하나씩 집어넣는 거라 상관없는데 `dequeue`할 때는 앞에 하나를 삭제하고, 앞에가 비면 안되니 뒤에 여러 아이템들을 앞으로 한 칸씩 땡기는 부분이 비효율적으로 보입니다.

![Untitled](https://user-images.githubusercontent.com/62836016/108008651-28d3fa80-7044-11eb-8780-e0132d8a3e46.png)

그래서 보다 효율적인 Queue를 만들었는데 아래와 같이 구현해볼 수 있습니다.

```swift
public struct Queue<T> {
  fileprivate var array = [T?]()
  fileprivate var head = 0
  
  public var isEmpty: Bool {
    return count == 0
  }

  public var count: Int {
    return array.count - head
  }
  
  public mutating func enqueue(_ element: T) {
    array.append(element)
  }
  
  public mutating func dequeue() -> T? {
    guard head < array.count, let element = array[head] else { return nil }

    array[head] = nil
    head += 1

    let percentage = Double(head)/Double(array.count)
    if array.count > 50 && percentage > 0.25 {
      array.removeFirst(head)
      head = 0
    }
    
    return element
  }
  
  public var front: T? {
    if isEmpty {
      return nil
    } else {
      return array[head]
    }
  }
}
```

기존 enqueue 부분은 그대로인데 dequeue 부분이 바뀌었죠?

 `public mutating func dequeue() -> T?` 이 부분을 살펴보도록 하겠습니다.

![Untitled (1)](https://user-images.githubusercontent.com/62836016/108008658-2c678180-7044-11eb-8374-8bf053fe7d11.png)

```swift
		array[head] = nil
    head += 1

    let percentage = Double(head)/Double(array.count)
    if array.count > 50 && percentage > 0.25 {
      array.removeFirst(head)
      head = 0
    }
    
```

바로 요부분에서 실질적으로 dequeue를 실행해주고 있습니다.

하나하나 살펴보도록 하겠습니다.

- array[head] = nil
→ head 값이 가르키는 곳을 빈 array로 바꿔준다.
- head += 1
→ head의 위치를 우측으로 한 칸 옮겨준다.
- let percentage: Double = Double(head) / Double(array.count)
→ nil 값을 정리하는 시점을 파악하기 위해 현재 head 위치 계산
예) 0.25면 총 element의 25%가 빠졌다는 의미
- if array.count > 50 && percentage > 0.25
→ Array의 갯수가 50보다 큰 경우 && percentage가 25% 보다 클 때
- array.removeFirst(head)
→ head의 위치까지 지워라
- head = 0
→ 그리고 다시 head의 위치를 0으로 셋팅해줘라

어때요? queue를 이용해서 삭제할 때는 보다 효율적인 방법으로 사용할 수 있겠죠?