`DataProvider` is a default implementation of `DataProviderProtocol` that manages single list of identifiable objects. More precisely this kind of data provider is responsible for:

* providing list of objects to the client firstly searching locally and then trying to fetch from remote source. Note that data provider only persists first page;
* performing synchronization of the first page of the list when triggered by special event.
* notifying observers when there are changes or errors during synchronization.

Let's consider usage of data provider based on example. Imagine there is an activity feed where a user can monitor different events and can scroll with pagination to load old events.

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

Data provider depends on implementations of data source<link here> and repository<link here>. To configure synchronization logic provide implementation of `DataProviderTriggerProtocol` which triggers data provider when needed to update local data. As one can see in current example we only interested to synchronize when new observer is added to data provider.

## Handling changes

Now, let's add an observer.

```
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
```