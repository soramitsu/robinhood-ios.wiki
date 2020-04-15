From the integration perspective List data provider interface can be described by the following diagram:

![DataProviderProtocol](images/DataProviderProtocol.png)

Client application instantiates concrete implementation of the interface described by the diagram:

![DataProvider](images/DataProvider.png)

List Data Provider depends on the data source which client's responsibility to implement and inject. Detailed diagram of the protocol is provided below:

![DataProviderSourceProtocol](images/DataProviderSourceProtocol.png)

Sequence diagram below describes flow when data refresh is triggered to new observer adding event:

![DataProvider-AddObserver](images/DataProvider-AddObserver.png)