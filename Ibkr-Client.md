# IbkrClient
The `IbkrClient` class provides an interface to the [IBKR REST API][ibkr-endpoints].

It shares some basic configuration with the `IbkrWsClient`. See [IBind Configuration - Construction Parameters][ibind-configuration-construction-parameters] section for more.

Basic usage of `IbkrClient`:

```python
from ibind import IbkrClient

c = IbkrClient()
c.tickle()
```

The `IbkrClient` class is a concrete implementation of the abstract [`RestClient`][rest-client.py] class. 

The `RestClient` provides a boilerplate support for common REST methods: `GET`, `POST` and `DELETE`, and handles the request/response processing of all API methods declared in the `IbkrClient`.


# Mapped endpoints

Almost all endpoints defined in the [IBKR REST API][ibkr-endpoints] are mapped to `IbkrClient` methods. Currently, the endpoint sections that are still NOT mapped are:

* Alerts
* FA Allocation Management
* FYIs and Notifications

Note:
* IBKR endpoints are not documented in this documentation. Please refer to the official [IBKR REST API][ibkr-endpoints] reference for full documentation.
* Endpoints' API implementation is categorised into Python class mixins. See [ibkr_client_mixins][ibkr-client-mixins] directory for implementation details.

[ibkr-endpoints]: https://ibkrcampus.com/ibkr-api-page/cpapi-v1/#endpoints
[ibind-configuration-construction-parameters]: https://github.com/Voyz/ibind/wiki/IBind-Configuration#-constructor-parameters
[rest-client.py]: https://github.com/Voyz/ibind/blob/master/ibind/base/rest_client.py
[ibkr-client-mixins]: https://github.com/Voyz/ibind/tree/master/ibind/client/ibkr_client_mixins