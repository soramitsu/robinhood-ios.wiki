From the integration perspective single value provider can be described by the diagram below:

![SingleValueProviderProtocol](images/SingleValueProviderProtocol.png)

Client application instantiates concrete implementation of the protocol described below:

![SingleValueProvider](images/SingleValueProvider.png)

Sequence diagram below describes flow when object refresh is triggered when new observer is added:

![AddObserver](images/SingleValueProvider-AddObserver.png)