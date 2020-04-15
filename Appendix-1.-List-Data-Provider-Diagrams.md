From the integration perspective List data provider interface can be described by the following diagram:

![DataProviderProtocol](images/DataProviderProtocol.png)

Client application instantiates concrete implementation of the interface described by the diagram:

![DataProvider](images/DataProvider.png)

Sequence diagram below describes flow when data refresh is triggered to new observer is adding event:

![DataProvider-AddObserver](images/DataProvider-AddObserver.png)