Extension Code 해석
```jsx
extension RestManager {
  // http method를 나타내는 열거형
  enum HttpMethod: String {
    case get
    case post
    case put
    case patch
    case delete
  }
 
  struct RestEntity {
    private var values: [String: String] = [:]
    // values라는 문자열 타입의 딕셔너리를 생성한다.
    
    mutating func add(
      value: String,
      forKey key: String) {
      values[key] = value
      // 새로운 딕셔너리 key: value 형태로 생성되어짐
    }
    
    func value(forKey key: String) -> String? {
      return values[key] //value만 나타내는 함수
    }
    
    func allValues() -> [String: String] {
      return values // 모든 value를 나타내는 함수
    }
    
    func totalItems() -> Int {
      return values.count // 모든 value의 갯수를 나타내는 함수
    }
  }
  
  /// Response
  struct Response {
    var httpStatusCode: Int = 0 // 요청 결과를 나타내는 상태코드
    var headers = RestEntity() // headers에 RestEntity 구조체 생성
    var response: URLResponse? // 응답한 결과를 들고있는 response
    
    init(fromURLResponse response: URLResponse?) {
    // URLResponse를 response와 fromURLResponse에 담는다.
      guard let response = response else { return }
      // *그 response를 언래핑해준다.
      self.response = response
      // *구조체 선언시 선언해둔 response는 위에 언래핑된 response를 쓰겠다.
      httpStatusCode = (response as? HTTPURLResponse)?.statusCode ?? 0
      //httpStatusCode에는 http 상태 코드가 nil이면 0, 아니면 http 상태 코드를 던져줘라
      if let headerFields = (response as? HTTPURLResponse)?.allHeaderFields {
      // *headerFields는 response에서 allHeaderFields를 언래핑하여 엑세스한 값이다.
        for (key, value) in headerFields {
        // headerFields를 key, value로 순회하면서
          headers.add(
          // 아래 형식으로 headers에 새로운 딕셔너리를 추가해라
            value: "\(value)",
            forKey: "\(key)"
          )
        }
      }
    }
  }
  
  ///Error case
  enum CustomError: Error { // 사용자지정 에러
    case failedToCreateRequest
  }
  
  ///Result
  struct Results {
    var data: Data? // 실제 데이터
    var response: Response? // 아까 위에 response 구조체를 ....
    var error: Error? //에러
    
    init(
      withData data: Data?,
      response: Response?,
      error: Error?
    ) {
      self.data = data
      self.response = response
      self.error = error
    }
    
    init(withError error: Error) {
      self.error = error
    }
  }
}

extension RestManager.CustomError: LocalizedError { //현지화된 에러메세지를 띄우기 위한 extension
  public var localizedDescription: String { // String타입: localizedDescription
    switch self {
    case .failedToCreateRequest: return NSLocalizedString("Unable to create the URLRequest object", comment: "") 
    // URL리퀘스트 객체를 생성할 수 없다는 오류 메세지
    }
  }
}

```
****



class RestManager 코드 해석

```jsx
class RestManager {
  /// Request
  var requestHttpHeaders = RestEntity()
  var urlQueryParameters = RestEntity()
  var httpBodyParameters = RestEntity()
  /// Optional
  var httpBody: Data?
  
  /// Response
  /// 1. Numeric status(http status code)
  /// 2. http headers
  /// 3. response body
  
  /// Making a request to a server
  func makeRequest( 
    toURL url: URL, //url
    withHttpMethod httpMethod: HttpMethod, //httpMethod
    completion: @escaping (_ result: Results) -> Void //요청결과
  ) {
    DispatchQueue.global(qos: .userInitiated).async { [weak self] in
      // 큐에 추가된 순서대로 순차적으로 하나 이상의 task를 실행 (약한 참조로)
      // qos level : userInitiated -> 터치하는 것을 우선순위로 올려서 앱의 성능을 좋게 한다.
      // enum구조로 된 Qos(quality of service)class는 DispatchQueue에서 수행할 작업 분류한다.
 
      let targetURL = self?.addURLQueryParameters(toURL: url)
      // targetURL 상수에 우리가 지정해둔 addURLQueryParameters function의 toURL값을 makeRequest url에 받아온다.

      let httpBody = self?.getHttpBody()
      // httpBody 상수명에 HttpBody에 있는 데이터를 담는 역할을 한다.

      guard let request = self?.prepareRequest(
      // request라는 상수명에 prepareRequest function에서 URLRequest부분을 담아 언래핑한다.
              withURL: targetURL, // withURL에는 targetURL을 담는다.
              httpBody: httpBody, // httpBody에는 httpBody를 담는다. 
              httpMethod: httpMethod) else { // httpMethod에는 httpMethod를 담는다. 그게 아니면 
        completion( // completion을 해야하는데 Results에 withError 를 반환한다.
          Results(withError: CustomError.failedToCreateRequest)
        )
        return // 에러를 리턴한다.
      }
      let sessionConfiguration = URLSessionConfiguration.default
      // URLSessionConfiguration을 통해 URLSession을 생성한다.
      // 이때 .default : 본 통신을 할 때 사용된다.(쿠키와 같은 저장 객체를 사용한다.)

      let session = URLSession(configuration: sessionConfiguration)
      // session이라는 상수에 URLSession 메소드에 내장되어있는
      // configuration을 sessionConfiguration로 담아라

      let task = session.dataTask(with: request) { (data, response, error) in
      // 위에 언래핑하여 담아둔 request를 dataTask 메소드를 사용하여 보낸다.
      // dataTask는 NSData 객체들을 이용해 특정 URL로부터 정보를 주고 받기 위해 사용된다.
        completion( //Results안에 데이터들을 리턴한다.
        Results( 
          withData: data,
          response: Response(fromURLResponse: response),
          error: error)
        )
      }
      task.resume()
      // 작업이 일시 중단된 경우, 다시 시작한다.
      // 새로 초기화 된 작업은 일시 중단된 상태에서 시작되므로
      // 꼭 resume 메소드를 호출하여 작업을 시작해야한다.
    }
  }
  
  // url 자체에서 데이터 가져오는 일 (이미지일 경우, 서버에 요청하는 것이라기 보다 오픈되어있는 것일 수도 있다.)
  // Fetching data from URL
  func getData(
    fromURL url: URL, // 데이터를 가져올 URL
    completion: @escaping (_ data: Data?) -> Void
    // completion시 데이터를 반환하거나 실패 시 0을 반환하는 completion handler
  ) {
    DispatchQueue.global(qos: .userInitiated).async {
    // 순차적으로 들어온 task들을 유저가 터치한 것을 우선으로 비동기 작업을 한다.

      let sessionConfiguration = URLSessionConfiguration.default
      // URLSessionConfiguration을 통해 URLSession을 생성한다.
      // 이때 .default : 본 통신을 할 때 사용된다.(쿠키와 같은 저장 객체를 사용한다.)
      let session = URLSession(configuration: sessionConfiguration)
      // session이라는 상수에 URLSession 메소드에 내장되어있는
      // configuration을 sessionConfiguration로 담아라
      let task = session.dataTask(with: url) { (data, response, error) in
      // 데이터를 가져와야하는 아래 코드대로 URL을 전달해야한다.

        guard let data = data else { completion(nil); return }
        // 데이터를 가져왔는 지 여부를 확인한 다음 실제 데이터 또는 nil을 전달하는 completion handler
        completion(data)
	// data를 가져오는 것
      }
      task.resume()
      // 다시 작업을 실행하라
    }
  }
  
  //POST, PUT 및 PATCH 리퀘스트는 HTTPBody를 사용하여 필요한 데이터를 보낸다.
  private func getHttpBody() -> Data? {
  // * getHttpBody function을 Data로 반환한다.
  // 이 메서드는 콘텐츠 유형 헤더가 지정되지 않았거나
  // 반환할 데이터가 없는 경우에 nil을 반환한다.

    guard let contentType = requestHttpHeaders.value(forKey: "Content-Type") else { return nil }
    // *RestEntity에 있는 requestHttpHeaders안에 있는 value값이 forKey: "content-Type"인 키를 찾으면 해당 키의 value 값을 찾고 없으면 nil을 리턴하여라
    // 헤더는 클라이언트와 서버 모두에 정보를 제공하는 데에 사용됩니다.
    // 인증 및 본문 내용에 대한 정보 제공 등 다양한 용도로 사용할 수 있다.
    // http header는 콜론으로 구분된 키-값 쌍이다.
    // curl를 사용하여 http header를 보낼 수 있다.

    if contentType.contains("application/json") {
      // *만약 contentType이 "application/json"를 포함하고 있으면
      // *즉, "application/json"이 true라면
      /// `httpBodyParameter` object must be converted into a JSON

      return try? JSONSerialization.data(
        // *JSONSerialization.data를 리턴해라
        // try? -> 에러 발생 시 nil을 반환한다.
        // 에러가 발생하지 않으면 반환타입은 옵셔널이다.
        // 반환타입이 없어도 사용가능하다.
        // JSONSerialization를 사용하여 JSON을 Foundation 개체로 변환하고 Foundation개체를 JSON으로 변환한다.
        // JSON 데이터를 담을 자료구조 - data
       
        withJSONObject: httpBodyParameters.allValues(),
        // *httpBodyParameters의 모든 value들을 지정된 값(Foundation?)은 JSON DATA 객체로 반환하고
        options: [.prettyPrinted, .sortedKeys]
        // *가독성을 위해!
        // *공백 들여쓰기 prettyPrinted 메소드와
        // *사전에 나와있는 정렬 상태로 만들어주는 sortedKeys 메소드를 사용한다.
      )
    } else if contentType.contains("application/x-www-form-urlencoded") {
      // *아니면 contentType이 "application/x-www-form-urlencoded"이 포함되어있다면
      let bodyString = httpBodyParameters.allValues().map {
        // *httpBodyParameters 객체에 저장된 모든 values들을 bodyString에
        // *아래 코드처럼 mapping 하여라

        "\($0)=\(String(describing: $1.addingPercentEncoding(withAllowedCharacters: .urlQueryAllowed)))"
        // *0번째 인자는 문자열로된 상태여야한다.
        // *1번째 인자는 urlQueryAllowed 형식에 맞춰 문자열로 인코딩한다.
      }.joined(separator: "&")
      // *그리고 "&"로 구분하여 배열의 원소들을 하나로 합쳐라

      return bodyString.data(using: .utf8)
      // *bodyString의 담긴 문자열을 utf8 인코딩을 사용하여 데이터로 리턴한다.
      // *아스키 기반 시스템에 의한 전송이나 저장에 적합한
      // *유니코드문자의 8 비트 표현인 utf8이다.
      // *유니코드란, 숫자와 글자, 즉 키와 값이 1:1로 매핑된 형태의 코드 인것이다.
    } else {
      // *아니면
      return httpBody
      // *httpBody: data를 리턴한다.
    }
  }
  
 private func prepareRequest(
    withURL url: URL?, // URL 주소
    httpBody: Data?, // 데이터로 가져올 부분
    httpMethod: HttpMethod // get, post, put, patch, delete를 인지하기 위해
  ) -> URLRequest? { 
  // URLRequest로 받을 것이다.
  // 리퀘스트가 nil일 수 있다.

    guard let url = url else { return nil } 
    // 옵셔널 파라미터를 받고있기 때문에 언래핑해준다.

    var request = URLRequest(url: url) 
    // url을 인스턴스화 시키는 과정이다.

    request.httpMethod = httpMethod.rawValue 
    // http method를 request안에 넣어주는 일
    for (header, value) in requestHttpHeaders.allValues() { 
    // http header의 모든 values를 request안에 넣어주는 일
      request.setValue(value, forHTTPHeaderField: header)
      // 헤더 필드의 값을 설정하는 메소드 
      // value: 헤더 필드의 새 값 / field: 설정할 헤더 필드의 이름
    }

    request.httpBody = httpBody 
    // http body를 request안에 넣어주는 일
    return request // request를 리턴한다.
  }
}
}
```