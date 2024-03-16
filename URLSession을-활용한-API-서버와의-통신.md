# URLSession(Networking) Unit Test
네트워크를 테스트하기 방법에는 크게 두 가지가 있을 것이다.

1. 실제 네트워크를 호출하여 테스트하는 방법
2. 실제 네트워크를 호출하지 않고 테스트하는 방법

첫번째 방법은 실제 네트워크를 호출해야하기 때문에 서버 및 네트워크 상황에 따라 결과가 달라질 수 있고, 테스트를 하기 위하여 일부러 실패하는 상황을 재현하는 것도 쉽지 않다.

두번째 방법은 추가적인 코드가 필요하여 코드가 길어질 수 있다는 단점이 있지만 테스트 케이스를 네트워크 상황과 관계없이 관리할 수 있다는 장점이 있다.

두 가지 방법 중 네트워크 상황을 고려하지 않아도 되고 테스트 케이스를 관리할 수 있는 두번째 방법으로 테스트 진행하기로 하였다.

<br>

## [준비 1] URLSession의 DataTask 살펴보기
실제 네트워크를 호출하지 않고 테스트하기 위해서는 네트워크를 호출하는 것처럼 가장할 수 있는 **가짜**가 필요하다. 가짜를 만들기 위해서 진짜 메서드—URLSession의 dataTask 메서드—를 살펴볼 필요가 있다.

`URLSession의 dataTask(with:completionHandler:)`의 completionHandler는 서버와 통신하여 얻은 결과를 **세 가지의 값**으로 전달해준다.
    
```swift
func dataTask(
    with request: URLRequest,
    completionHandler: @escaping @Sendable (Data?, URLResponse?, Error?) -> Void
) -> URLSessionDataTask
```

1. **data**: 서버에서 반환한 데이터
2. **response**: HTTP headers 및 status code와 같은 응답 metadata를 제공하는 객체. HTTP 또는 HTTPS 요청을 하는 경우 **HTTPURLResponse** 객체가 반환됨
3. **error**: 요청 성공시 nil 반환, 실패시 error 객체 반환

위 세 가지 값을 **우리가 원하는 값으로 설정**하고, 이 결과값을 전달해주는 가짜를 만드는 것이 관건이다.
이를 위하여 [1Consumption님의 코드](https://github.com/1Consumption/PhotoApp)를 참고하여 두 가지 프로토콜을 정의하는 방식을 채택하였다.

<br>

## [준비 2] 네트워킹을 위한 프로토콜 정의
1. **Requestable 프로토콜**
    - URLSession의 `dataTask(with:completionHandler:)`와 동일한 메서드 선언
    ```swift
    protocol Requestable {
        func dataTask(
            with urlRequest: URLRequest,
            completionHandler: @escaping (Data?, URLResponse?, Error?) -> Void
        ) -> URLSessionDataTask
    }
    ```

2. **NetworkManageable 프로토콜**
    - 외부에서 주입받은 Requestable을 채택한 프로퍼티를 활용하여 실제 네트워킹을 수행하는 메서드 선언
    ```swift
    protocol NetworkManageable {
        var requester: Requestable { get }

        func fetchData(
            from url: URL?,
            method: HTTPMethod,
            header: [HTTPHeader]?,
            completion: @escaping (Result<Data, NetworkError>) -> Void
        ) -> URLSessionDataTask?
    }
    ```

<br>

## [테스트 1] 다양한 네트워크 상황 재연
Requestable를 사용하여 아래와 같이 상황별 네트워크 케이스를 만들 수 있다.

- **SuccessRequester**: 서버로부터 성공적인 응답을 받아 data와 200 응답 코드를 받음
    ```swift
    final class SuccessRequester: Requestable {
        private let data: Data

        init(data: Data = Data()) {
            self.data = data
        }

        func dataTask(with urlRequest: URLRequest, completionHandler: @escaping (Data?, URLResponse?, Error?) -> Void) -> URLSessionDataTask         {
            completionHandler(
                data,
                HTTPURLResponse(url: urlRequest.url!,
                                statusCode: 200,
                                httpVersion: nil,
                                headerFields: nil),
                nil)
            return URLSession.shared.dataTask(with: urlRequest)
        }
    }
    ```

- **FailedRequester**: 아래는 여러 실패 케이스 중 요청 오류 및 응답 코드 400에 관한 예시 코드임
    ```swift
    final class RequestFailedRequester: Requestable {
        func dataTask(with urlRequest: URLRequest, completionHandler: @escaping (Data?, URLResponse?, Error?) -> Void) -> URLSessionDataTask         {
            completionHandler(nil, nil, NetworkError.requestFailed)
            return URLSession.shared.dataTask(with: urlRequest)
        }
    }

    final class InvalidStateCodeRequester: Requestable {
        func dataTask(with urlRequest: URLRequest, completionHandler: @escaping (Data?, URLResponse?, Error?) -> Void) -> URLSessionDataTask         {
            completionHandler(nil,
                              HTTPURLResponse(
                                url: urlRequest.url!,
                                statusCode: 400,
                                httpVersion: nil,
                                headerFields: nil),
                              nil)
            return URLSession.shared.dataTask(with: urlRequest)
        }
    }
    ```

<details>
     <summary> 테스트 코드 </summary>
    
```swift
func testSuccess() {
    let expectation = XCTestExpectation(description: "requestSuccess")
    var resultData: Data?

    networkManager = NetworkManager(requester: SuccessRequester())
    networkManager.fetchData(from: URL(string: "success"),
                             method: .get,
                             header: nil) { result in
        switch result {
        case .success(let data):
            resultData = data
            expectation.fulfill()
        case .failure(_):
            XCTFail()
        }
    }
    wait(for: [expectation], timeout: 5.0)
    XCTAssertNotNil(resultData)
}
    
func testFailureWithRequestFailed() {
    failureCase(description: "requestFailed",
                requester: RequestFailedRequester(),
                networkError: .requestFailed)
}
    
private func failureCase(description: String, requester: Requestable, path: String = "failure", networkError: NetworkError, time: TimeInterval = 0) {
    let expectation = XCTestExpectation(description: description)

    networkManager = NetworkManager(requester: requester)
    networkManager.fetchData(from: URL(string: path),
                             method: .get,
                             header: nil) { result in
        switch result {
        case .success(_):
            XCTFail()
        case .failure(let error):
            XCTAssertEqual(error, networkError)
            expectation.fulfill()
        }
    }
    wait(for: [expectation], timeout: 5.0)
}
```
</details>

<br>

## [테스트 2] 실제 네트워크 상태와 상관없는 테스트

NetworkManageable를 채택한 `MockSuccessNetworkManager`과 `MockFailureNetworkManager` 클래스를 통해 실제 네트워크 상태와 관계 네트워킹을 하는 메서드들(ex. ImageManager의 fetchImage등)을 테스트할 수 있다.

- **MockSuccessNetworkManager**: 네트워킹에 성공하였다고 가정하여 data를 반환함
    ```swift
    func fetchData(from url: URL?, method: HTTPMethod, header: [HTTPHeader]?, completion: @escaping (Result<Data, NetworkError>) -> Void) -> URLSessionDataTask? {
        self.url = url
        self.method = method
        self.header = header
        self.callCount += 1
        
        DispatchQueue.global().asyncAfter(deadline: delay) {
            completion(.success(self.data))
        }
        
        return nil
    }
    ```
- **MockFailureNetworkManager**: 네트워킹에 실패하였다고 가정하여 error를 반환함
    ```swift
    func fetchData(from url: URL?, method: HTTPMethod, header: [HTTPHeader]?, completion: @escaping (Result<Data, NetworkError>) -> Void) -> URLSessionDataTask? {
        self.url = url
        self.method = method
        self.header = header
        self.callCount += 1
        
        completion(.failure(error))
        
        return nil
    }
    ```

<details>
     <summary> 테스트 코드 </summary>
    
```swift
func testFetchImage() {
    let expectation = XCTestExpectation(description: "fetchImage")
    expectation.expectedFulfillmentCount = 1

    let data: Data = image!.jpegData(compressionQuality: 1)!
    let networkManager = MockSuccessNetworkManager(data: data)
    imageManager = ImageManager(networkManager: networkManager)

    imageManager.fetchImage(url: URL(string: "sample1")) { result in
        switch result {
        case .success(let image):
            networkManager.verify(url: URL(string: "sample1"),
                                  method: .get,
                                  header: nil)
            XCTAssertNotNil(image)
            expectation.fulfill()
        case .failure:
            XCTFail()
        }
    }
    wait(for: [expectation], timeout: 5.0)
}

func testFetchImageFailure() {
    let expectation = XCTestExpectation(description: "fetchImageFailure")

    let networkManager = MockFailureNetworkManager(error: .noData)
    imageManager = ImageManager(networkManager: networkManager)

    imageManager.fetchImage(url: URL(string: "sample1")) { result in
        switch result {
        case .success:
            XCTFail()
        case .failure:
            expectation.fulfill()
        }
    }
    wait(for: [expectation], timeout: 5.0)
}
```
</details>

<br>

## 결과
두 개의 프로토콜을 활용하여 아래와 같이 네트워크와 관련된 테스트 커버리지를 14.7%에서 94.4%로, 23.0%에서 100.0%로 올릴 수 있었다.

### Before
- <img src="https://github.com/DasanKim/ios-box-office/assets/106504779/f58a4308-01ff-4209-aada-4e4f1968f621" width="600">
- <img src="https://github.com/DasanKim/ios-box-office/assets/106504779/b8347524-dc10-4a7f-b591-3482907a505e" width="600">

### After
- <img src="https://github.com/DasanKim/ios-box-office/assets/106504779/2e79da5c-7f61-4813-8b9e-86b38ad77ef7" width="600">
- <img src="https://github.com/DasanKim/ios-box-office/assets/106504779/bae16f7b-c38a-46ac-95a9-dc245923ad05" width="600">
- <img src="https://github.com/DasanKim/ios-box-office/assets/106504779/38d2c53b-45c9-4c45-8484-31d32975023f" width="600">
