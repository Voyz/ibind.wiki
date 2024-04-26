# IbkrWsClient

The IbkrWsClientclass provides an interface to the [IBKR WebSocket API][ibkr-websocket].

`IbkrWsClient` is a concrete implementation of the `WsClient` abstract base class, which is a collection of functionalities that facilitate connecting to a WebSocket API:

* Threading - managing the lifecycle of the WebSocket processing thread.
* Connection - taking care of establishing and re-establishing the WebSocket connection
* Subscriptions - managing WebSocket channel subscriptions and distributing messages accordingly
* Queues - providing an asynchronous interface to consume the data received

On top of these base functionalities, the `IbkrWsClient` implements message processing and connectivity handling specific to the [IBKR WebSocket API][ibkr-websocket].

# Using IbkrWsClient



[ibkr-websocket]: https://ibkrcampus.com/ibkr-api-page/cpapi-v1/#websockets 