*This library is currently being beta-tested. See something that's broken? Did we get something wrong? [Create an issue and let us know!][issues]*


<p align="center">
    <a id="ibind" href="#ibind">
        <img src="https://github.com/Voyz/ibind/blob/master/media/ibind_logo.png" alt="IBind logo" title="IBind logo" width="600"/>
    </a>
</p>
<p align="center">
    <a href="https://opensource.org/licenses/Apache-2.0">
        <img src="https://img.shields.io/badge/License-Apache%202.0-blue.svg"/>
    </a>
    <a href="https://github.com/Voyz/ibind/releases">
        <img src="https://img.shields.io/pypi/v/ibind?label=version"/> 
    </a>
</p>

[IBind][home] is a REST and WebSocket client library for [Interactive Brokers Client Portal Web API.][ibkr-api].

This Wiki is the official documentation of IBind.

* Setup
  * [Installation][installation]
  * [Authentication][authentication]
  * [OAuth 1.0a][oauth1a]
  * [Advanced OAuth 1.0a][advanced-oauth1a]
* Usage
  * [IBind Configuration][ibind-configuration]
  * [IbkrClient][ibkr-client]
  * [IbkrWsClient][ibkr-ws-client]
  * [Advanced REST][advanced-rest]
  * [Advanced WebSocket][advanced-websocket]
* API Reference
  * [API Reference - IbkrClient][api-ibkr-client] 
  * [API Reference - IbkrWsClient][api-ibkr-ws-client] 
  * [API Reference - Utils][api-utils] 

Additionally, see the [Examples][examples] directory for various example usages:

* [rest_01_basic][rest_01_basic]
* [rest_02_intermediate][rest_02_intermediate]
* [rest_03_stock_querying][rest_03_stock_querying]
* [rest_04_place_order][rest_04_place_order]
* [rest_05_marketdata_history][rest_05_marketdata_history]
* [rest_06_options_chain][rest_06_options_chain]
* [rest_07_bracket_orders][rest_07_bracket_orders]
* [rest_08_oauth][rest_08_oauth]
* [ws_01_basic][ws_01_basic]
* [ws_02_intermediate][ws_02_intermediate]
* [ws_03_market_history][ws_03_market_history]


----
#### Next
Learn about [Installation][installation].



[home]: https://github.com/Voyz/ibind/wiki
[installation]: https://github.com/Voyz/ibind/wiki/Installation
[authentication]: https://github.com/Voyz/ibind/wiki/Authentication
[oauth1a]: https://github.com/Voyz/ibind/wiki/OAuth-1.0a
[advanced-oauth1a]: https://github.com/Voyz/ibind/wiki/Advanced-OAuth-1.0a
[ibind-configuration]: https://github.com/Voyz/ibind/wiki/IBind-Configuration
[ibkr-client]: https://github.com/Voyz/ibind/wiki/Ibkr-Client
[ibkr-ws-client]: https://github.com/Voyz/ibind/wiki/Ibkr-Ws-Client
[advanced-websocket]: https://github.com/Voyz/ibind/wiki/Advanced-WebSocket
[advanced-rest]: https://github.com/Voyz/ibind/wiki/Advanced-REST
[api-ibkr-client]: https://github.com/Voyz/ibind/wiki/API-Reference-%E2%80%90-IbkrClient
[api-ibkr-ws-client]: https://github.com/Voyz/ibind/wiki/API-Reference-%E2%80%90-IbkrWsClient
[api-utils]: https://github.com/Voyz/ibind/wiki/API-Reference-%E2%80%90-Utils
[examples]: https://github.com/Voyz/ibind/tree/master/examples

[ibkr-api]: https://ibkrcampus.com/ibkr-api-page/webapi-doc/
[issues]: https://github.com/Voyz/ibind/issues

[rest_01_basic]: https://github.com/Voyz/ibind/blob/master/examples/rest_01_basic.py
[rest_02_intermediate]: https://github.com/Voyz/ibind/blob/master/examples/rest_02_intermediate.py
[rest_03_stock_querying]: https://github.com/Voyz/ibind/blob/master/examples/rest_03_stock_querying.py
[rest_04_place_order]: https://github.com/Voyz/ibind/blob/master/examples/rest_04_place_order.py
[rest_05_marketdata_history]: https://github.com/Voyz/ibind/blob/master/examples/rest_05_marketdata_history.py
[rest_06_options_chain]: https://github.com/Voyz/ibind/blob/master/examples/rest_06_options_chain.py
[rest_07_bracket_orders]: https://github.com/Voyz/ibind/blob/master/examples/rest_07_bracket_orders.py
[rest_08_oauth]: https://github.com/Voyz/ibind/blob/master/examples/rest_08_oauth.py
[ws_01_basic]: https://github.com/Voyz/ibind/blob/master/examples/ws_01_basic.py
[ws_02_intermediate]: https://github.com/Voyz/ibind/blob/master/examples/ws_02_intermediate.py
[ws_03_market_history]: https://github.com/Voyz/ibind/blob/master/examples/ws_03_market_history.py