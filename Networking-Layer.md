# Networking Layer

One of the main core parts of this app, it allows to communicate via https protocol to the outside and retrieve the data required to show on the app.
It has been completely redesigned and migrated to combine

## Network Service

Base generic class where it main purpose is performing requests to the outside world. It was built by using protocol `ServiceManagerProtocol` and generics to handle decodable models.

### Old Network Service (Deprecated)

The old Network Service was built using `URLSession` to perform the request and a `completionHandler` to pass the data obtained to the code who called it.

```Swift
protocol ServiceManagerProtocol {
    func performRequest<T>(apiURL: URL, completionHandler: @escaping (T?, NetworkError?) -> Void) where T: Decodable, T: Encodable
}

class NetworkServiceManager: ServiceManagerProtocol {
    func performRequest<T>(apiURL: URL, completionHandler: @escaping (T?, NetworkError?) -> Void) where T: Decodable, T: Encodable {
  
        let sharedSession = URLSession.shared
  
        sharedSession.dataTask(with: apiURL) { data, response, error in
            if let data = data {
                do {
                    let resp = try JSONDecoder().decode(T.self, from: data)
                    completionHandler(resp, nil)
                } catch {
                    completionHandler(nil, .someError)
                }
            }
            }.resume()
    }
}
```

> **Note:** This network service is being deprecated.

### New Network Service

The newer version has a many advantages over the old one:

- The addition of an `Endpoint` param to handle all the needs of the request to be made.
- Written in **Combine** Apple reactive framework.
- Reduces noticeable the amount of code needed on the repositories.

```Swift
protocol ServiceManagerProtocol {
    func performRequest<T: Decodable>(endpoint: Endpoint) -> AnyPublisher<T, NetworkError>
}

class NetworkServiceManager: ServiceManagerProtocol {
    func performRequest<T: Decodable>(endpoint: Endpoint) -> AnyPublisher<T, NetworkError> {
        let sharedSession = URLSession.shared
  
        let sessionConfig = URLSessionConfiguration.default
        sessionConfig.timeoutIntervalForRequest = TimeInterval(endpoint.timeout)
  
        if endpoint.path.url == nil {
            return AnyPublisher(Fail<T, NetworkError>(error: NetworkError.invalidUrl))
        }
  
        return sharedSession
            .dataTaskPublisher(for: endpoint.getURLRequest())
            .tryMap { output in
                guard output.response is HTTPURLResponse else {
                    throw NetworkError.serverError(errorCode: 0, errorDescription: "Server error")
                }
                return output.data
  
            }
            .decode(type: T.self, decoder: JSONDecoder())
            .mapError { error in
                NetworkError.decodingError(errorDescription: String(describing: error))
            }
            .eraseToAnyPublisher()
    }
}
```

## Endpoint

Is a new protocol added to have all the request params in just one place

```Swift
public protocol Endpoint {
    var path: MLPath { get }
    var method: HTTPMethod { get }
    var headers: [String: String] { get }
    var body: Data? { get }
    var timeout: Float { get }
}
```

## MLEnvironment

A simple enum to handle app environment.

```Swift
public enum MLEnvironment: String, CaseIterable {
    case staging
    case production
}
```

It has an extension to retreive the API's **baseURL** based on the current app environment

```Swift
extension MLEnvironment {
    var baseURL: String {
        switch self {
        case .staging:
            return "<Project Staging Base URL>" 
        case .production:
            return "<Project Production Base URL>"
        }
    }
}
```


## HTTPMethod

A simple enum to declare all the available Http methods to be used for the requests.

```Swift
public enum HTTPMethod: String {
    case GET
    case POST
    case PUT
    case DELETE
    case PATCH
}
```

Currently it supports:

* `GET`
* `POST`
* `PUT`
* `DELETE`
* `PATCH`