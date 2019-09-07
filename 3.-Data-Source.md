## List Data Provider Source

List Data Provider Source is responsible for fetching list of objects or single object by identifier from remote source. [`DataProvider`](https://github.com/soramitsu/robinhood-ios/wiki/List-Data-Provider) requires it as a dependency. One way to create such type of source is to implement `DataProviderSourceProtocol`. However in this case it should be repeated for each endpoint for which data must be cached. Another approach is to use `AnyDataProviderSource` directly as described below:

```
let fetchByPage = { (page: UInt) -> BaseOperation<[Activity]> in
  let requestFactory = BlockNetworkRequestFactory {
    var request = URLRequest(url: ...)
    ...
    return request
  }

  let resultFactory = AnyNetworkResultFactory<[Activity]> { (data) in
      // parse response here and return list of activities
  }

  return NetworkOperation<[Activity]>(requestFactory: requestFactory, resultFactory: resultFactory)
}

let fetchById = { (modelId: String) -> BaseOperation<Activity> in
  let requestFactory = BlockNetworkRequestFactory {
     var request = URLRequest(url: ...)
     ...
     return request
  }

  let resultFactory = AnyNetworkResultFactory<Activity> { (data) in
      // parsing response here and return an activity
  }

  return NetworkOperation<Activity>(requestFactory: requestFactory, resultFactory: resultFactory)
}

let source = AnyDataSource(base: self, fetchByPage: fetchByPage, fetchById: fetchById)

...

```

As one can see we construct blocks which returns [network operations](https://github.com/soramitsu/robinhood-ios/wiki/Operations) to fetch list of objects and object by identifier. This blocks are executed internally when source needs to communicate with remote server.