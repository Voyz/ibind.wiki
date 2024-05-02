# Core Functionality 
IBind's core functionality consists of two client classes:

* [`IbkrClient`][ibkr-client-docs] - for [IBKR REST API][ibkr-endpoints]
  
  Using the `IbkrClient` requires constructing it with appropriate arguments, then calling the API methods.

* [`IbkrWsClient`][ibkr-ws-client-docs] - for [IBKR WebSocket API][ibkr-websockets]
  
  Using the `IbkrWsClient` involves handling three areas:

  * Managing its lifecycle. It is asynchronous and it will run on a separate thread, hence we need to construct it, start it and then manage its lifecycle on the originating thread.
  * Subscribing and unsubscribing. It is subscription-based, hence we need to specify which channels we want to subscribe to and remember to unsubscribe later.
  * Consuming data. It uses a queue system, hence we need to access these queues and consume their data.

Their usage differs substantially. Users are encouraged to familiarise themselves with the `IbkrClient` class first.

# Client Portal Gateway Dependency

You need to have a running Java-based [Client Portal Gateway][gateway] in order to successfully communicate with the IBKR CP Web API. 

We recommend using [IBeam][ibeam] to automate and simplify starting the Gateway and keeping it alive. 
<p align="left">
    <a id="ibeam" href="https://github.com/Voyz/ibeam">
        <img src="https://github.com/Voyz/ibeam/blob/master/media/ibeam_logo.png" alt="IBeam logo" title="IBeam logo" width="300"/>
    </a>
</p>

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