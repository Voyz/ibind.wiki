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

# Advanced API

Majority of the IBKR endpoints' mapping is implemented by performing a simple REST request. For example:
```python
class SessionMixin():
    def authentication_status(self: 'IbkrClient') -> Result:
        return self.post('iserver/auth/status')

    ...
```

In several cases, IbkrClient implements additional logic to allow more sophisticated interaction with the IBKR endpoints.

The advanced API methods are:

* [security_stocks_by_symbol](#security_stocks_by_symbol) (contract mixin)
* [stock_conid_by_symbol](#stock_conid_by_symbol) (contract mixin)
* marketdata_history_by_symbol (marketdata mixin)
* marketdata_unsubscribe (marketdata mixin)
* marketdata_history_by_symbols (marketdata mixin)
* place_order (order mixin)
* modify_order (order mixin)

## <a name="security_stocks_by_symbol"></a> security_stocks_by_symbol

IBKR provides access to multiple exchanges, markets and instruments for most symbols. As a result, when searching for a stock by symbol using the `trsrv/stocks` endpoint, the API will frequently return more than one security. 
```python

{
    "AAPL": [
        {
            "assetClass": "STK",
            "chineseName": "&#x82F9;&#x679C;&#x516C;&#x53F8;",
            "contracts": [
                {"conid": 265598, "exchange": "NASDAQ", "isUS": True},
                {"conid": 38708077, "exchange": "MEXI", "isUS": False},
                {"conid": 273982664, "exchange": "EBS", "isUS": False},
            ],
            "name": "APPLE INC",
        },
        {
            "assetClass": "STK",
            "chineseName": None,
            "contracts": [{"conid": 493546048, "exchange": "LSEETF", "isUS": False}],
            "name": "LS 1X AAPL",
        },
        {
            "assetClass": "STK",
            "chineseName": "&#x82F9;&#x679C;&#x516C;&#x53F8;",
            "contracts": [{"conid": 532640894, "exchange": "AEQLIT", "isUS": False}],
            "name": "APPLE INC-CDR",
        },
    ]
}
```

To facilitate specifying which security we want to operate on, the `security_stocks_by_symbol` provides a filtering mechanism. To use it, each stock that you'd want to search for can be expressed as an instance of the `StockQuery` dataclass:

```python
@dataclass
class StockQuery():
    """
    A class to encapsulate query parameters for filtering stock data.

    Attributes:
        symbol (str): The stock symbol to query.
        name_match (Optional[str], optional): A string pattern to match against stock names. Optional.
        instrument_conditions (Optional[dict], optional): Key-value pairs representing conditions to apply to
            stock instruments. Each condition is matched exactly against the instrument's attributes.
        contract_conditions (Optional[dict], optional): Key-value pairs representing conditions to apply to
            stock contracts. Each condition is matched exactly against the contract's attributes.
    """
    symbol: str
    name_match: Optional[str] = field(default=None)
    instrument_conditions: Optional[dict] = field(default=None)
    contract_conditions: Optional[dict] = field(default=None)
```

When using the `StockQuery`, apart from specifying the `symbol` to search for, we can provide additional filters that will be used to narrow down our stock search query, eg.:

```python
from ibind import IbkrClient, StockQuery

c = IbkrClient()
queries = [StockQuery('AAPL', contract_conditions={'exchange': 'MEXI'})]
stocks = c.security_stocks_by_symbol(queries, default_filtering=False)
```

This will call the `trsrv/stocks` endpoint and filter the result to contracts whose exchange is equal to `MEXI`:

```python
{
    "AAPL": [
        {
            "assetClass": "STK",
            "chineseName": "&#x82F9;&#x679C;&#x516C;&#x53F8;",
            "contracts": [{"conid": 38708077, "exchange": "MEXI", "isUS": False}],
            "name": "APPLE INC",
        }
    ]
}
```

Note:
* A `isUS=True` contract condition is applied to all calls of this method by default. Disable by setting `security_stocks_by_symbol(..., default_filtering=False)`.
* You can call this method with `str` arguments instead of `StockQuery`. These will be interpreted as `StockQuery` arguments with no filtering.
* You can call this method with one or many arguments, eg. `security_stocks_by_symbol('AAPL')` or `security_stocks_by_symbol(['AAPL', 'GOOG'])`
* You can mix `str` and `StockQuery` arguments, eg.: `security_stocks_by_symbol(['AAPL', StockQuery('GOOG')])`

## <a name="stock_conid_by_symbol"></a> stock_conid_by_symbol

Most of the IBKR endpoints require us to specify securities' numerical contract IDs (usually shortened to _conid_) rather than symbols.

```python
c.contract_information_by_conid('AAPL') # INVALID
c.contract_information_by_conid(265598) # VALID
```

`stock_conid_by_symbol` method facilitates acquiring conids for stock symbols using the same filtering functionality as the [security_stocks_by_symbol](#security_stocks_by_symbol). 

* Importantly, this method will raise a `RuntimeError` unless all of the filtered stocks return exactly one instrument and one contract. 
* As a result, exactly one conid can be acquired for each symbol, prompting the users to tweak the `StockQuery` arguments until this is true. 
* This ensures that there is no ambiguity when searching for conids.

Note:
* This one instrument and one contract limitation is not present in the `security_stocks_by_symbol` method.

Eg.:
```python
from ibind import IbkrClient, StockQuery

stock_queries = [
    StockQuery('AAPL', contract_conditions={'exchange': 'MEXI'}),
    'HUBS',
    StockQuery('GOOG', name_match='ALPHABET INC - CDR')
]
conids = c.stock_conid_by_symbol(stock_queries, default_filtering=False).data
print(conids)

{'AAPL': 38708077, 'GOOG': 532638805, 'HUBS': 169544810}
```

[ibkr-endpoints]: https://ibkrcampus.com/ibkr-api-page/cpapi-v1/#endpoints
[ibind-configuration-construction-parameters]: https://github.com/Voyz/ibind/wiki/IBind-Configuration#-constructor-parameters
[rest-client.py]: https://github.com/Voyz/ibind/blob/master/ibind/base/rest_client.py
[ibkr-client-mixins]: https://github.com/Voyz/ibind/tree/master/ibind/client/ibkr_client_mixins