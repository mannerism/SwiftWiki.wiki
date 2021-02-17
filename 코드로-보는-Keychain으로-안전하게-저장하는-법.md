프로젝트를 진행하다 로그인 후 Access Token을 관리하기 위한 방법으로 키체인을 살펴보게 되었습니다.

### Access Token(액세스 토큰)이란?

---

- API에 엑세스 하기 위해 애플리케이션에서 사용할 수 있는 보안 자격 정보(?)입니다.
- 액세스 토큰은 불투명한 문자열 또는 JWT일 수 있습니다.
- 토큰 보유자가 인증되었음을 API에 알립니다.

—

### Keychain Service(키체인)이란?

---
<img width="669" alt="스크린샷 2021-02-09 오전 10 43 54" src="https://user-images.githubusercontent.com/62836016/107323418-94b8df00-6ae9-11eb-9236-d264c32702e9.png">
  

사용자가 애플리케이션을 사용할 때 **민감한 데이터들을 안전하게 저장**하는 것은 매우 중요하기 때문에

MacOS와 IOS에서는 암호화된 저장소(데이터 베이스), **키체인 서비스**를 제공합니다.

—

- **KeyChain 전체 코드보기**

    ```swift
    import UIKit

    class KeyChain {
      // #1
      open var loggingEnabled = false
      
      private init() {}
      public static let shared = KeyChain()
      
      // #2
      open subscript(key: String) -> String? {
        get {
          return load(withKey: key)
        } set {
          DispatchQueue.global().sync(flags: .barrier) {
            self.save(newValue, forKey: key)
          }
        }
      }
      
      // #3
      private func save(_ string: String?, forKey key: String) {
        let query = keychainQuery(withKey: key)
        let objectData: Data? = string?.data(using: .utf8, allowLossyConversion: false)
        
        if SecItemCopyMatching(query, nil) == noErr {
          if let dictData = objectData {
            let status = SecItemUpdate(query, NSDictionary(dictionary: [kSecValueData: dictData]))
            logPrint("Update status: ", status)
          } else {
            let status = SecItemDelete(query)
            logPrint("Delete status: ", status)
          }
        } else {
          if let dictData = objectData {
            query.setValue(dictData, forKey: kSecValueData as String)
            let status = SecItemAdd(query, nil)
            logPrint("Update status: ", status)
          }
        }
      }
      
      // #4
      private func load(withKey key: String) -> String? {
        let query = keychainQuery(withKey: key)
        query.setValue(kCFBooleanTrue, forKey: kSecReturnData as String)
        query.setValue(kCFBooleanTrue, forKey: kSecReturnAttributes as String)
        
        var result: CFTypeRef?
        let status = SecItemCopyMatching(query, &result)
        
        guard
          let resultsDict = result as? NSDictionary,
          let resultsData = resultsDict.value(forKey: kSecValueData as String) as? Data,
          status == noErr
        else {
          logPrint("Load status: ", status)
          return nil
        }
        return String(data: resultsData, encoding: .utf8)
      }
      
      // #5
      private func keychainQuery(withKey key: String) -> NSMutableDictionary {
        let result = NSMutableDictionary()
        result.setValue(kSecClassGenericPassword, forKey: kSecClass as String)
        result.setValue(key, forKey: kSecAttrService as String)
        result.setValue(
          kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly,
          forKey: kSecAttrAccessible as String)
        return result
      }
      
      // #6
      private func logPrint(_ items: Any...) {
        if loggingEnabled {
          print(items)
        }
      }
    }
    ```

__

### #1 - KeyChain Class 및 싱글톤 개체 생성하기

---

먼저 KeyChain 이라는 class를 만들어줍니다.

```swift
import UIKit

class KeyChain {
}
```

그 다음 해당 KeyChain을 싱글톤 객체로 만들어주는 작업을 진행합니다.

```swift
// #1
open var loggingEnabled = false
  
private init() {}
public static let shared = KeyChain()
```

#1

`public static let shared = KeyChain()`

싱글톤 객체로 shared라는 인스턴스를 생성하였습니다.

싱글톤 객체 특성상 다른 곳에서도 shared를 불러 사용할 수 있습니다.

__

### #2 - open subscript 선언하기

---

#2를 살펴보기 앞서 서브 스크립트에 대해 살펴보겠습니다.

```swift
// #2
open subscript(key: String) -> String? {
	// #2-1
	get {
		return load(withKey: key)
	// #2-2
	} set {
		DispatchQueue.global().sync(flags: .barrier) {
		  self.save(newValue, forKey: key)
                }
        }
}
```

서브 스크립트란?

---

콜렉션, 리스트, 시쿼스 등 집합의 특정 member elements에 간단하게 접근할 수 있는 문법입니다.

서브 스크립트를 사용하면 추가적인 메소드없이 특정 값을 할당하거나 가져올 수 있습니다.

서브 스크립트의 문법

---

```swift
subscript(index: Int) -> Int {
	get {
		// 반환 값
	} set {
		// set 액션
	}
}
```

1. 메소드와 연산 프로퍼티 선언과 비슷합니다.

2. 서브 스크립트는 `read-write`와 `read only`만 가능합니다.

3. set에 대한 인자 값을 따로 지정하지 않으면 기본 값으로 `newValue`를 사용합니다.

4. 읽기 전용으로 선언하고 싶다면 아래와 같이 get, set을 따로 선언하지 않으면 

    `get`으로 동작하게 되어서 읽기 전용으로 선언됩니다.

```swift
subscript(index: Int) -> Int {
	// 반환 값
}
```

5. `subscript(index: Int) -> Element { get set }`

    이때 index는 액세스할 요소의 위치입니다.

#2

```swift
 open subscript(key: String) -> String? { get set }
```

'string타입으로 되어있는 key에 접근하기 위한 서브 스크립트를 열어라' 이런 말이겠죠?

#2-1

```swift
	// #2-1
	get {
		return load(withKey: key)

	// #2-2
	} set {
		DispatchQueue.global().sync(flags: .barrier) {
                  self.save(newValue, forKey: key)
                }
	}
```

#2-1 & #2-2 

서브 스크립트의 문법처럼 get, set으로 구조가 이루어져 있습니다.

#2-1

key만 넣었을 때는 get으로 쓰입니다. 

get은 저장된 값을 읽어올 때 사용하는데 아래 지정한 private func인 load에 withKey 매개 변수를 반환하는 역할을 합니다.

#2-2

key를 넣고 값을 저장하면 set이라고 볼 수 있습니다.

set은 flags: .barrier는 작업 항목이 동시 대기열에 제출될 때 장벽 블록으로 작동하도록 합니다. 동시 대기열에서만 차이를 만들고, 장벽이 끝나기 전에 제출된 다른 모든 블록이 완료되고 나서 장벽 블록이 실행됩니다.

save는 아래 private 으로 선언된 function을 말합니다.

__

### #3 - private func save 만들기

---

private으로 선언되어 있는 save 함수는 어떤 함수인지 살펴보겠습니다.

```swift
// #3
  private func save(_ string: String?, forKey key: String) {
    // #3-1
    let query = keychainQuery(withKey: key)
    // #3-2
    let objectData: Data? = string?.data(using: .utf8, allowLossyConversion: false)
    // #3-3
    if SecItemCopyMatching(query, nil) == noErr {
      if let dictData = objectData {
        let status = SecItemUpdate(query, NSDictionary(dictionary: [kSecValueData: dictData]))
        logPrint("Update status: ", status)
      // #3-4
      } else {
        let status = SecItemDelete(query)
        logPrint("Delete status: ", status)
      }
    // #3-5
    } else {
      if let dictData = objectData {
        query.setValue(dictData, forKey: kSecValueData as String)
        let status = SecItemAdd(query, nil)
        logPrint("Update status: ", status)
      }
    }
```

#3

액세스 토큰을 받을 string과 원하는 key값에 저장하는 함수입니다.

#3-1

전체 코드 아래 private으로 선언되어 있는 `keychainQuery` 함수를 query라는 상수에 담아보겠습니다.

#3-2

네트워크 전송이나 파일 저장 등을 위해서 문자열을 인코딩하여 Data로 변경해야 할 때가 있습니다.

문자열의 직렬화에는 어떤 인코딩을 사용할 것인지가 반드시 필요한데 기본적으로`data(using:allowLossyConversion:)` 이 사용됩니다.

→ 주어진 인코딩을 사용하여 인코딩된 수신자의 표현을 포함하는 객체를 반환합니다. 만약 `allowLossyConversion` 를 True로 하게될 경우, 변환 중에 일부 문자가 제거되거나 변경될 수 있습니다.

#3-3

```swift
if SecItemCopyMatching(query, nil) == noErr {
	if let dictData = objectData {
		let status = SecItemUpdate(query, NSDictionary(dictionary: [kSecValueData: dictData]))
		logPrint("Update status: ", status)
	}
```

만일 query와 result값이 nil이라면 에러가 나지 않는다면 아래 구문을 실행시킵니다.

먼저 `SecItemCopyMatching` 이란?

```swift
public func SecItemCopyMatching(
_ query: CFDictionary,
_ result: UnsafeMutablePointer<CFTypeRef?>?
) -> OSStatus
```

→ 검색 쿼리와 일치하는 하나 이상의 키체인 항목을 반환하거나 특정 키체인 항목의 속성을 복사하는 function 입니다.

옵셔널로 선언된 objectData를 `if let`으로 언래핑한 값을 dicData에 대입합니다.

`SecItemUpdate` 란? 검색 쿼리와 일치하는 항목을 수정하는 function입니다. 

```swift
public func SecItemUpdate(
_ query: CFDictionary, 
_ attributesToUpdate: CFDictionary
) -> OSStatus
```

keychain query 는 CFDictionary 타입의 데이터 집합을 인자값으로 받아 사용합니다. 따라서 이를 상속받은 `NSDictionary`나 NSMutableDictionary 타입을 사용할 수 있습니다.

`kSecValueData` 란? 항목의 데이터 `키` 를 뜻합니다.

```swift
if SecItemCopyMatching(query, nil) == noErr {
	if let dictData = objectData {
		let status = SecItemUpdate(query, NSDictionary(dictionary: [kSecValueData: dictData]))
		logPrint("Update status: ", status)
	}
```

매치되는 키값이 있고, 언래핑한 objectData가 nil이 아니라면 우리는 업데이트를 하고, 만약 그게 아니라면 #3-4로 넘어갑니다.

```swift
logPrint("Update status: ", status)
```

전체 코드 하단에 private function으로 선언한 logPrint를 사용하여 현재 업데이트 상태를 출력합니다.

#3-4

```swift
} else {
	let status = SecItemDelete(query)
        logPrint("Delete status: ", status)
}
```

`SecItemDelete`는 검색 쿼리와 일치하는 항목을 제거하는 function입니다.

SecItemUpdate처럼 logPrint를 사용하여 현재 삭제한 상태를 출력합니다.

#3-5

```swift
} else {
	if let dictData = objectData {
		query.setValue(dictData, forKey: kSecValueData as String)
                let status = SecItemAdd(query, nil)
                logPrint("Update status: ", status)
        }
}
```

매치되는 게 아예 없다면 SecItemAdd 함수를 이용하여 새로 추가합니다.

__

### #4 - private func Load 만들기

---

```swift
  // #4
  private func load(withKey key: String) -> String? {
    // #4-1
    let query = keychainQuery(withKey: key)
    query.setValue(kCFBooleanTrue, forKey: kSecReturnData as String)
    query.setValue(kCFBooleanTrue, forKey: kSecReturnAttributes as String)
    
    // #4-2
    var result: CFTypeRef?
    let status = SecItemCopyMatching(query, &result)
    
    // #4-3
    guard
      let resultsDict = result as? NSDictionary,
      let resultsData = resultsDict.value(forKey: kSecValueData as String) as? Data,
      status == noErr
    else {
      logPrint("Load status: ", status)
      return nil
    }
    return String(data: resultsData, encoding: .utf8)
  }
```

#4

해당 키 값에 있는 값을 가져올 때 쓰는 function입니다.

#4-1

```swift
// #4-1
let query = keychainQuery(withKey: key)
query.setValue(kCFBooleanTrue, forKey: kSecReturnData as String)
query.setValue(kCFBooleanTrue, forKey: kSecReturnAttributes as String)
```

액세스 토큰을 받은 query에 있는 데이터를 로드하기 위한 과정입니다.

kCFBooleanTrue → 글로벌 변수인 부울 True 값

kSecReturnData → 값이 항목 데이터를 반환할 지 여부를 나타내는 부울인 키

kSecReturnAttributes → 항목 속성을 반환할 지 여부를 나타내는 부울 값을 갖는 키

#4-2

```swift
// #4-2
var result: CFTypeRef?
let status = SecItemCopyMatching(query, &result)
```

CFTypeRef → Core Foundation 객체에 대한 형식화되지 않은 일반 참조

status에는 SecItemCopyMatching한 상태를 담습니다.

#4-3

```swift
guard let resultsDict = result as? NSDictionary,
      let resultsData = resultsDict.value(forKey: kSecValueData as String) as? Data, 
			status == noErr
    else {
      logPrint("Load status: ", status)
      return nil
    }
return String(data: resultsData, encoding: .utf8)
```

result값과 딕셔너리 형태로 받은 resultsDict 상수도 언래핑하여 줍니다. status가 에러가 나지 않는다면 그대로 String값을 반환하고, 만약 에러가 난다면 Load status를 출력해주고, nil을 반환합니다.

__

### #5 - private func keychainQuery 만들기

---

```swift
private func keychainQuery(withKey key: String
) -> NSMutableDictionary {
  let result = NSMutableDictionary()
  result.setValue(
  kSecClassGenericPassword, 
  forKey: kSecClass as String
  )
  result.setValue(key, forKey: kSecAttrService as String)
  result.setValue(
    kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly,
    forKey: kSecAttrAccessible as String
  )
  return result
}
```

#5

키체인 쿼리 함수는 키체인에 맞는 특성을 사용하여 딕셔너리를 만드는 기능을 합니다. 해당 딕셔너리는 IOS에서 키체인에 저장하기 위해 필요한 것 1)key  2)value 3)저장하고자 하는 값 들을 셋팅해줍니다.

kSecClassGenericPassword → 일반 비밀번호 항목을 나타내는 값입니다.

kSecAttrService → 항목의 서비스를 나타내는 문자열인 키입니다.

kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly → 사용자가 단말기를 한 번 잠금 해제할 때까지 다시 시작한 후 키체인 항목의 데이터에 액세스할 수 없습니다.

kSecAttrAccessible → 키 체인 항목에 액세스할 수 있는 시기를 나타내는 값입니다.

__

### #6 - private func logPrint 만들기

---

```swift
// #6
private func logPrint(_ items: Any...) {
	if loggingEnabled {
	  print(items)
        }
}
```