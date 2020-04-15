From the integration perspective streamable provider interface can be described by the following diagram:

![StreamableProviderProtocol](images/StreamableProviderProtocol.png)

Client application instantiates concrete implementation of the interface described by the diagram:

![StreamableProvider](images/StreamableProvider.png)

Streamable provider depends on the data source which client's responsibility to implement and inject. Detailed diagram of the protocol is provided below:

![StreamableProviderSourceProtocol](images/StreamableProviderSource.png)

Sequence diagram below describes flow when data refresh is triggered to new observer adding event:

![AddObserver](images/StreamableProvider-AddObserver.png)