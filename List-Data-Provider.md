`DataProvider` is a default implementation of `DataProviderProtocol` that manages single list of identifiable objects. More precisely this kind of data provider is responsible for:

* providing list of objects and single object (by id) to the client firstly searching locally and then trying to fetch from remote source. The data provider only persists first page;
* performing synchronisation of the first page of the list when triggered by special event.
* notifying observers when there are changes or errors after synchronisation.

Let's consider usage of data provider based on example. Imagine there is an activity feed where a user can monitor different events and can scroll with pagination to load old events.

## Initialization

## Handling changes

Firstly, we need to initialise our data provider.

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

        activityFeedDataProvider.addCacheObserver(self,
                                                  deliverOn: .main,
                                                  executing: changesBlock,
                                                  failing: failBlock,
                                                  options: options)
```