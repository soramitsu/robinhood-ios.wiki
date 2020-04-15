Repository is important part of the framework taking responsibility for data storage. Currently only Core Data based implementation exist which diagram is provided below:


![](images/CoreDataRepository.png)

As can be seen repository depends on database service implementation:


![](images/CoreDataServiceProtocol.png)


However a client application can implement special protocol to provide separate data storage to use together with data providers:


![](images/DataProviderRepositoryProtocol.png)