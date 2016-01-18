## Usage

### Making a Request

```swift
import Alamofire

Alamofire.request(.GET, "https://httpbin.org/get")
```
```swift
import BothamNetworking

BothamAPIClient(baseEndpoint: "https://httpbin.org").GET("/get") { _ in }
```

### Response Handling

```swift
Alamofire.request(.GET, "https://httpbin.org/get", parameters: ["foo": "bar"])
         .responseJSON { response in
             print(response.request)  // original URL request
             print(response.response) // URL response
             print(response.data)     // server data
             print(response.result)   // result of response serialization

             if let JSON = response.result.value {
                 print("JSON: \(JSON)")
             }
         }
```
```swift
BothamAPIClient(baseEndpoint: "https://httpbin.org").GET("/get", parameters: ["foo": "bar"]) { result in
    if case let .Success(response) = result {
        print(response)
        print(response.body)
    }
    result.mapJSON { json -> () in
        print(json)
    }
}
```
#### Response Handler

```swift
Alamofire.request(.GET, "https://httpbin.org/get", parameters: ["foo": "bar"])
         .response { request, response, data, error in
             print(request)
             print(response)
             print(data)
             print(error)
          }
```

```swift
BothamAPIClient(baseEndpoint: "https://httpbin.org").GET("/get", parameters: ["foo": "bar"]) { result in
    if case let .Success(response) = result {
        print(response)
        print(response.body)
    } else if case let .Failure(error) = result {
        print(error)
    }
}
```

#### Response JSON Handler

```swift
Alamofire.request(.GET, "https://httpbin.org/get")
         .responseJSON { response in
             debugPrint(response)
         }
```

```swift
BothamAPIClient(baseEndpoint: "https://httpbin.org").GET("/get") { result in
    result.mapJSON { json -> () in
        debugPrint(json)
    }
}
```

```swift
Alamofire.request(.POST, "https://httpbin.org/post")

Alamofire.request(.PUT, "https://httpbin.org/put")

Alamofire.request(.DELETE, "https://httpbin.org/delete")
```

```swift
let client = BothamAPIClient(baseEndpoint: "https://httpbin.org")

client.POST("/post") { _ in }

client.PUT("/put") { _ in }

client.DELETE("/delete") { _ in }
```

### Parameters

#### GET Request With URL-Encoded Parameters

```swift
Alamofire.request(.GET, "https://httpbin.org/get", parameters: ["foo": "bar"])
// https://httpbin.org/get?foo=bar
```

```swift
let client = BothamAPIClient(baseEndpoint: "https://httpbin.org")
client.GET("/get", parameters: ["foo": "bar"]) { _ in }
// https://httpbin.org/get?foo=bar
```
#### POST Request With URL-Encoded Parameters

```swift
let parameters = [
    "foo": "bar",
    "baz": ["a", 1],
    "qux": [
        "x": 1,
        "y": 2,
        "z": 3
    ]
]

Alamofire.request(.POST, "https://httpbin.org/post", parameters: parameters)
// HTTP body: foo=bar&baz[]=a&baz[]=1&qux[x]=1&qux[y]=2&qux[z]=3
```

```swift
let body = [
    "foo": "bar",
    "baz": ["a", 1],
    "qux": [
        "x": 1,
        "y": 2,
        "z": 3
    ]
]

client.POST("/post", body: body) { _ in }
// HTTP body: foo=bar&baz[]=a&baz[]=1&qux[x]=1&qux[y]=2&qux[z]=3
```
#### POST Request with JSON-encoded Parameters

```swift
let parameters = [
    "foo": [1,2,3],
    "bar": [
        "baz": "qux"
    ]
]

Alamofire.request(.POST, "https://httpbin.org/post", parameters: parameters, encoding: .JSON)
// HTTP body: {"foo": [1, 2, 3], "bar": {"baz": "qux"}}
```

```swift
let body = [
    "foo": [1,2,3],
    "bar": [
        "baz": "qux"
    ]
]

client.POST("/post", body: body, headers: ["Content-Type": "application/json"]) { _ in }
// HTTP body: {"foo": [1, 2, 3], "bar": {"baz": "qux"}}
```