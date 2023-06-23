One of the main core parts of this app, it allows to communicate via https protocol to the outside and retrieve the data required to show on the app.

It has been completely redesigned and migrated to combine

# Network Service

Base generic class where it main purpose is performing requests to the outside world. It was built by using protocol `ServiceManagerProtocol` and generics to handle decodable models.

## Old Network Service (Deprecated)

The old Network Service was built using `URLSession` to perform the request and a `completionHandler` to pass the data obtained to the code who called it.

Here is an example of how the `NetworkServiceManager` class used to be:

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

## New Network Service

The newer version has a many advantages over the old one:

- The addition of an `Endpoint` param to handle all the needs of the request to be made.
- Written in **Combine** Apple reactive framework.
- Reduces noticeable the amount of code needed on the repositories.

Here is an example of how the `NetworkServiceManager` class looks nowadaws:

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

# Endpoint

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

# MLEnvironment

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

# HTTPMethod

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

# Repository

This is the last part of our network layer, the conection between our features and the network service.
The main purpose is to concentrate the Endpoint configuration, including path, HTTPMethod, headers, body, timeout, etc. And then doing the request, isolating who is using it and resulting in a simple method call. 

With this, the Business logic part does not need to carry this task. Acomplishing **Single Responsability Principle or SRP** of `SOLID`.

## Old Repository 

The old repository used to have a lot of code, most of it was to configure the URL that our old Network service required.

Here is an example of how the repository of `ProductList` Screen used to be:

```Swift
protocol ProductDetailRepositoryProtocol {
    func getItemDescription(itemId: String, completionHandler: @escaping (ItemDescriptionModel?, Error?) -> Void)
}

class ProductDetailRepository: ProductDetailRepositoryProtocol {
    var urlComponents: URLComponents = {
        var urlComponents = URLComponents()
        urlComponents.scheme = MLMiniConstants.API.SCHEME
        urlComponents.host = MLMiniConstants.API.ML_HOST
        urlComponents.path = MLMiniConstants.API.ML_MLA_DETAIL_PRODUCT_PATH
        return urlComponents
    }()
    let service: ServiceManagerProtocol?
  
    required init(_ service: ServiceManagerProtocol){
        self.service = service
    }
  
    func getItemDescription(itemId: String, completionHandler: @escaping (ItemDescriptionModel?, Error?) -> Void) {
        urlComponents.path = "\(MLMiniConstants.API.ML_MLA_DETAIL_PRODUCT_PATH)\(itemId)"
  
        if let url = urlComponents.url {
            service?.performRequest(apiURL: url) { (response: ItemResponseModel?, error: Error?) -> Void in
                if (error != nil){
                    completionHandler(nil, error)
                } else {
                    completionHandler(response?.toModel(), nil)
                }
            }
        } else {
            completionHandler(nil,NetworkError.invalidUrl)
        }
    }
}
```


## New Repository

Newer repository is having noticeable less code than the old one, this is caused by the Endpoint entity carrying around all the URL assembly for us.

Here is an example of how the repository of `ProductList` Screen looks nowadaws:

```Swift
protocol ProductListRepositoryProtocol {
    func getProductListData(productName: String) -> AnyPublisher<APIResponseModel, NetworkError>
}

class ProductListRepository: ProductListRepositoryProtocol {
    private let service: ServiceManagerProtocol
  
    required init(_ service: ServiceManagerProtocol){
        self.service = service
    }
  
    func getProductListData(productName: String) -> AnyPublisher<APIResponseModel, NetworkError> {
        let parameters = [MLMiniConstants.API.ML_QUERY_PARAM: productName]
        let endpoint = MLEndpoint(path: MLPath(path: MLMiniConstants.API.ML_MLA_PRODUCT_PATH, parameters: parameters))
        return service.performRequest(endpoint: endpoint)
    }
}
```