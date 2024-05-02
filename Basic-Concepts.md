# Core Functionality 
IBind's core functionality consists of two client classes:

* [`IbkrClient`][ibkr-client-docs] - for [IBKR REST API][ibkr-endpoints]
* [`IbkrWsClient`][ibkr-ws-client-docs] - for [IBKR WebSocket API][ibkr-websockets]

Their usage differs substantially. Users are encouraged to familiarise themselves with the `IbkrClient` class first.

# Client Portal Gateway Dependency

You need to have a running Java-based [Client Portal Gateway][gateway] in order to successfully communicate with the IBKR CP Web API. 

We recommend using [IBeam][ibeam] to automate and simplify starting the Gateway and keeping it alive. 

[IBeam][ibeam] (the authentication tool) is also built and maintained by the authors of IBind (this Python client library), and the two projects are meant to support one another.

----
#### Next

Learn about the [IbkrClient][ibkr-client-docs].

[ibkr-client-docs]: https://github.com/Voyz/ibind/wiki/Ibkr-Client
[ibkr-ws-client-docs]: https://github.com/Voyz/ibind/wiki/Ibkr-Ws-Client
[ibkr-endpoints]: https://ibkrcampus.com/ibkr-api-page/cpapi-v1/#endpoints
[ibkr-websockets]: https://ibkrcampus.com/ibkr-api-page/cpapi-v1/#websockets
[gateway]: https://ibkrcampus.com/ibkr-api-page/cpapi-v1/#start-step-two-copyBtn
[ibeam]: https://github.com/Voyz/ibeam