# Combine

Moya provides an optional `Combine` implementation of
`MoyaProvider` that does a few interesting things. Instead of
calling the `request()` method and providing a callback closure
to be executed when the request completes, we use `Publisher`s.

To use the Combine extensions, import `CombineMoya` in addition
to `Moya` and use your `MoyaProvider` instance as usual. The
Combine extensions require iOS 13.0, macOS 10.15, tvOS 13.0,
or watchOS 6.0 or later.

```swift
import Combine
import CombineMoya
import Moya

let provider = MoyaProvider<GitHub>()
var cancellables = Set<AnyCancellable>()
```

After that simple setup, you're off to the races.
`requestPublisher(_:callbackQueue:)` returns an
`AnyPublisher<Response, MoyaError>`:

```swift
provider.requestPublisher(.zen)
    .sink(receiveCompletion: { completion in
        if case let .failure(error) = completion {
            // handle the error
            print(error)
        }
    }, receiveValue: { response in
        // do something with the data
        print(response.data)
    })
    .store(in: &cancellables)
```

You can also use `requestWithProgressPublisher(_:callbackQueue:)`
to track progress of your request. It returns an
`AnyPublisher<ProgressResponse, MoyaError>`:

```swift
provider.requestWithProgressPublisher(.zen)
    .sink(receiveCompletion: { completion in
        if case let .failure(error) = completion {
            // handle the error
            print(error)
        }
    }, receiveValue: { progressResponse in
        if let response = progressResponse.response {
            // do something with response
            print(response.data)
        } else {
            print("Progress: \(progressResponse.progress)")
        }
    })
    .store(in: &cancellables)
```

It's important to remember that the network request is not
started until the publisher is subscribed to. Keep the
`AnyCancellable` returned by `sink` (for example by storing it
in a `Set<AnyCancellable>` as above) for as long as you want
the request to continue: if the subscription is cancelled, or
the `AnyCancellable` is deinitialized, before the request
completes, the request is canceled.

If the request completes normally, two things happen:

1. The publisher sends a value, a `Moya.Response` instance.
2. The publisher finishes.

If the request produces an error (typically a `URLSession`
error), then it sends a `MoyaError` failure instead.

The `Moya.Response` class contains a `statusCode`, some `data`,
and a(n optional) `HTTPURLResponse`. You can use these values
however you like in `sink` or `map` calls.

To make things even awesomer, Moya provides some extensions to
`Publisher` (where the output is `Response` and the failure is
`MoyaError`) that make dealing with `Moya.Response`s really
easy.

- `filter(statusCodes:)` takes a range of status codes. If the
  response's status code is not within that range, an error is
  produced.
- `filter(statusCode:)` looks for a specific status code, and
  errors if it finds anything else.
- `filterSuccessfulStatusCodes()` filters status codes that
  are in the 200-range.
- `filterSuccessfulStatusAndRedirectCodes()` filters status
  codes that are in the 200-300 range.
- `mapImage()` tries to map the response data to a `UIImage`
  (or `NSImage` on macOS) instance and errors if unsuccessful.
- `mapJSON()` tries to map the response data to a JSON object
  and errors if unsuccessful.
- `mapString()` tries to map the response data to a string and
  errors if unsuccessful.
- `mapString(atKeyPath:)` tries to map a response data key
  path to a string and errors if unsuccessful.
- `map(_:atKeyPath:using:failsOnEmptyData:)` tries to map the
  response data to a `Decodable` type and errors if
  unsuccessful.

For example, to decode a `Decodable` model and only accept
successful status codes (where `User` is your own `Decodable` model):

```swift
provider.requestPublisher(.userProfile("ashfurrow"))
    .filterSuccessfulStatusCodes()
    .map(User.self)
    .sink(receiveCompletion: { completion in
        if case let .failure(error) = completion {
            // handle the error
            print(error)
        }
    }, receiveValue: { user in
        // do something with the user
        print(user)
    })
    .store(in: &cancellables)
```

Publishers of `ProgressResponse` get two additional operators:

- `filterCompleted()` maps each progress response that has a
  completed `Response` to that response, dropping progress-only
  events.
- `filterProgress()` maps each incomplete progress response to
  its `progress` value (`Double`), dropping the completed
  response.
