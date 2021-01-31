우리는 font 파일을 적용할 때 아래처럼 오류가 발생할 때가 있습니다.

### 1차적으로 확인해줘야 할 부분은

---
<img width="955" alt="스크린샷 2021-01-31 오후 7 57 31" src="https://user-images.githubusercontent.com/62836016/106382501-60fffa00-6403-11eb-938d-af4c6d59d41c.png">
  
- Font 파일을 불러왔는지
- Info.plist에 추가했는지

    → .ttf 까지 전부 다 써줬는지 확인

위 2가지 사항입니다.
  

<img width="396" alt="스크린샷 2021-01-31 오후 8 05 08" src="https://user-images.githubusercontent.com/62836016/106382557-b936fc00-6403-11eb-8957-4c17a76ce367.png">

그런데 위 2가지 사항 모두 다 작업을 완료했는데도 때때로 커스텀 폰트를 적용할 때 오류가 발생합니다.

이 때 우리는 **폰트 파일의 이름과 폰트 명이 다를 수 있다**는 것을 생각해야합니다.

폰트 파일 이름은 Spoqa Han Sans Bold.ttf 라서 아래와 같이 쓰지만

```swift
label.font = UIFont(name: "Spoqa Han Sans Bold", size: 30)
```

진짜 지정되어 있는 폰트명은 다를 수 있다는 것이죠.

예를 들면 `SpoqaHanSans-Bold` 이런 식으로요.

따라서 손 쉽게 폰트명을 찾아볼 수 있는 방법을 알려드리고자 합니다.

아래 코드를 SceneDelegate.swift 파일 함수에 넣으면 됩니다.

```swift
for fontFamily in UIFont.familyNames {
	for fontName in UIFont.fontNames(forFamilyName: fontFamily) {
		print(fontName)
	}
}
```

아래 처럼 넣어주면 끝입니다.

```swift
func scene(
	_ scene: UIScene, 
	willConnectTo session: UISceneSession, 
	options connectionOptions: UIScene.ConnectionOptions
) { 
// 다른 코드들은 생략하겠습니다..
	for fontFamily in UIFont.familyNames {
		for fontName in UIFont.fontNames(forFamilyName: fontFamily) {
			print(fontName)
	        }
	}
}
```

그러고 Run을 해주면 console창에 폰트들이 뜹니다.

  
<img width="684" alt="스크린샷 2021-01-31 오후 8 18 48" src="https://user-images.githubusercontent.com/62836016/106382650-572ac680-6404-11eb-9971-0554f166f1df.png">

여기서 citrl + f 를 눌러 찾고자하는 폰트 이름을 간략하게 검색하면 진짜 폰트명을 찾을 수 있게 됩니다.

위에서 추측한 것처럼

폰트 파일 명은 `Spoqa Han Sans Bold` (.ttf 생략) 이지만,

실제 시스템 상에서 볼 수 있는 폰트명은 `SpoqaHanSans-Bold` 입니다 🙂



자 그러면 다시 폰트를 적용시켜보겠습니다.

```swift
label.font = UIFont(name: "SpoqaHanSans-Bold", size: 30)
```

잘 적용이 되는 것을 볼 수 있습니다!
  
<img width="399" alt="스크린샷 2021-01-31 오후 8 21 22" src="https://user-images.githubusercontent.com/62836016/106382607-04510f00-6404-11eb-8edd-9c33a0ef620f.png">