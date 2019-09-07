`DataProvider` is a default implementation of `DataProviderProtocol` that manages single list of identifiable objects. More precisely this kind of data provider is responsible for:

* providing list of objects to the client firstly searching locally and then trying to fetch from remote source. Note that data provider only persists first page;
* performing synchronization of the first page of the list when triggered by special event.
* notifying observers when there are changes or errors during synchronization.

Let's consider usage of data provider based on example. Imagine there is an activity feed where a user can monitor different events and can scroll with pagination to load old events. List Data Provider is designed for such use cases.

## Initialization

Firstly, we need to initialise our data provider

```
let source: AnyDataProviderSource<Activity> = ...
let repository: CoreDataRepository<Activity, CDActivity> = ...
let refreshTrigger = DataProviderEventTrigger.onAddObserver

let dataProvider = DataProvider(source: source,
                            cache: cache,
                            updateTrigger: updateTrigger)

```

Data provider depends on implementations of [data source](https://github.com/soramitsu/robinhood-ios/wiki/Data-Source#list-data-provider-source) and repository<link here>. To configure synchronization logic we need to provide implementation of `DataProviderTriggerProtocol` which triggers data provider when an interested event is detected. As one can see in current example we only interested to run synchronization when new observer is added.

## Handling changes

Now, let's add an observer.

```
func setupDataProvider() {
  let changesBlock = { [weak self] (changes: [DataProviderChange<Activity>]) -> Void in
    for let change in changes {
      switch change {
        case .insert(let activity):
          // handle insertion here
        case .update(let activity):
          // handle update here
        case .delete(let activityId):
        // handle activity remove
      }
    }
  }

  let failBlock = { [weak self] (error: Error) -> Void in
    // handle error here
  }

  let options = DataProviderObserverOptions(alwaysNotifyOnRefresh: true,
                                          waitsInProgressSyncOnAdd: false)

  dataProvider.addCacheObserver(self,
                                deliverOn: .main,
                                executing: changesBlock,
                                failing: failBlock,
                                options: options)
}
```

Most important part here is ```options``` parameter. In current setup we want to be always notified when synchronization completes. More precisely, updateBlock will be executed even with empty updates list and failure closure will be executed when synchronization completes with error. Switching first parameter to false allows to receive only not empty list of changes and ignore any errors (except ones occurring when data provider tries to add an observer). The second parameter controls whether observer adding procedure must wait until in progress synchronization completes.

## Paginating

Remember list data provider caches only the first page of the list however one can use ```fetch(page:completionBlock:)``` to fetch any page. If it is the first page than data provider tries to fetch it from the repository first and goes to the remote source only in case of empty result. One more remark for the method is that **it doesn't modify repository** to avoid conflicts with main synchronization mechanism.

```
func loadNext() {
  guard canFetchNext else {
    return
  }

  dataProvider.fetchPage(page: currentPage + 1) { (result) in
    // handle new page
  }
}
```

## Animating Changes

In iOS application, we usually display a list of data using UITableView or UICollectionView. However it is not trivial to apply animation when there are changes because one need to calculate which rows/sections are changed. To overcome the problem we recommend to use ```ListDifferenceCalculator``` class. Here is a small example to start with:

```
func configureDifferenceCalculator() {
  let sortBlock: (Activity, Activity) -> Bool = { $0.timestamp < $1.timestamp }
  differenceCalculator = ListDifferenceCalculator(initialItems: [], sortBlock: sortBlock)
}
```

As you can see firstly we need to come up with a closure which defines order of activities (usually timestamps are used). Note, that one can also provide initial activities. Finally, we will modify handling of changes a little bit:

```
func setupDataProvider() {
  let changesBlock = { (changes: [DataProviderChange<Activity>]) -> Void in
    self.differenceCalculator.apply(changes: changes)
    
    self.view.update(self.differenceCalculator.lastDifferences)
  }
  
  ...
  
}
```

One more remark: there is no need to store a list of activities locally, because it can be accessed via ```differenceCalculator.allItems``` property.

## Reloading

Usually, we also want to allow user to refresh data, for example, using pull-to-refresh feature. We recommend to handle it by calling ```dataProvider.refresh()``` method which tries to manually synchronize the first page and deliver changes to corresponding closure passed when observer is added to data provider.