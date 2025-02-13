# Feature not fully released, documentation in progress...

If you prefer to communicate with the Client Portal Web API without the need to start the CP Gateway (eg. through [IBeam][ibeam]), you can use [OAuth 1.0a][ibkr-oauth1a].

This page covers the OAuth 1.0a support in IBind.

* [Enabling OAuth 1.0a](#enabling_oauth1a)
* [Acquiring the DH Prime](#acquiring_dh_prime)
* [Using OAuth 1.0a in IBind](#using_oauth1a_in_ibind)
* [Advanced OAuth 1.0a Configuration](#advanced_oauth1a_configuration)
* [WebSockets with OAuth 1.0a](#websockets_with_oauth1a)
* Examples
* Mention OAuth 2.0

## <a name="enabling_oauth1a"></a> Enabling OAuth 1.0a

### Prerequisites
1. An IBKR "Pro" account. There should be no explicit approval needed for basic OAuth access, see notes below.
2. [openssl][openssl] installed.

### OAuth 1.0a Setup
1. On your machine run the following commands:
    ```
    openssl genrsa -out private_signature.pem 2048
    openssl rsa -in private_signature.pem -outform PEM -pubout -out public_signature.pem
    openssl genrsa -out private_encryption.pem 2048
    openssl rsa -in private_encryption.pem -outform PEM -pubout -out public_encryption.pem
    openssl dhparam -out dhparam.pem 2048
    ```
1. Visit the IBKR OAuth setup page: https://ndcdyn.interactivebrokers.com/oauth/?loginType=1&action=OAUTH&clt=0#/configuration
1. Log in with your "live" credentials ("paper" credentials won't work)
1. Read the terms and conditions
1. You should now land on the OAuth setup page. At the time of writing this, it looks something like this:

    [screenshot]

1. Fill out as follows:
    1. Consumer Key: A 9 character password **you** choose (it will convert any alpha characters to upper-case, valid characters are 0-9, A-Z)
    1. Click "Save Key"
    1. Public Signing Key: Upload the `public_signature.pem` file generated in step 1
    1. Public Encryption Key: Upload the `public_encryption.pem` file generated in step 1
    1. Diffie-Hellman Parameters: Upload the `dhparam.pem` file generated in step 1
1. The next step will generate your "Access Token" and "Access Token Secret." - they will **not** re-appear when you revisit this page.
1. Click "Generate Token". Copy these tokens and store them somewhere safe.
1. Click the toggle switch at the top of the page for "Enable OAuth Access"

### Notes
- It can take up to 24 hours for OAuth access to be established. [citation needed]
- As noted on the [IBKR Web API documentation](https://www.interactivebrokers.com/campus/ibkr-api-page/web-api/#introduction-0):

> Much of the Web API's Trading functionality is offered to our clients without any approval process, and the available features are determined primarily by the capabilities of a client's username and account(s).
> However, many Account Management features are only suitable for clients with certain institutional account structures, and the specifics of their usage will vary according to many factors, such as the Interactive Brokers business entity that carries the client's account structure, or the type of accounts within that structure.
> Consequently, the majority of the Web API's Account Management functionality is not immediately available for client use without a review and approval by Interactive Brokers. We encourage our institutional clients to contact their Sales Representative for an introduction to this process and the considerations involved.

- If you lose your Access Token and/or Access Token Secret, you can regenerate new ones, but you'll need to update your variables if you do as they will have changed.


## <a name="acquiring_dh_prime"></a> Acquiring the DH Prime

To use OAuth 1.0a, you'll need to provide a DH Prime extracted from the `dhparam.pem` file generated in the previous section.

Run this Python script to extract the DH Prime:
```python
import subprocess
import re

# Run OpenSSL command to read DH parameters
result = subprocess.run(["openssl", "dhparam", "-in", "dhparam.pem", "-text"], capture_output=True, text=True)

# Extract the prime (P) value from the OpenSSL output
match = re.search(r"prime:\s*((?:\s*[0-9a-fA-F:]+\s*)+)", result.stdout)

if match:
    # Extract the raw text containing hex values
    prime_hex = match.group(1)

    # Remove spaces, colons, and newlines to get a clean hexadecimal number
    prime_hex_cleaned = re.sub(r"[\s:]", "", prime_hex)

    print(prime_hex_cleaned)  # Final cleaned P value in hexadecimal
else:
    print("No prime (P) value found in the OpenSSL output.")
```

The result should be a hex string similar to this one:
```
00f6220dbb372eb7b734ef426c3dc68014ad46d51b9423073f40a5dc747b0d12aac75490534b114186e8dc303c3ec392e4853e2c340131ba72082ecaaf6bf577778
1620a661e95768dfe3d86292408f5d8d3e1f3e90a8096d18e8b8c1c42e0c074bbff6b9c16983f60559927538be1cd668d79411111def4d2094754cbdc28b82270bf
f75fedd2ffcf3eef6538877393587112d33abc449bfb7d4be8effa4460baf65986adc30f3cf2c38e4f633a3052e209bd6eb7680734031a12a7c982efdb222ed001a
9bce460d1f3d32a845b70c3d383c7645a9962028585945f0a8baf0d2d544aafcc400461cc77ba67ccd2340c22adbcd4709b3b1d723b0fdd9539c95a83
```

## <a name="using_oauth1a_in_ibind"></a> Using OAuth 1.0a in IBind

In order to use OAuth 1.0a you're required to provide a number of parameters in one of the two ways:

- As environment variables
- As constructor parameters of `IbkrClient` class

### Environment Variables 

Set the following environment variables:

1. `IBIND_OAUTH1A_USE_OAUTH` set to `True`.
1. `IBIND_OAUTH1A_CONSUMER_KEY`: The consumer key configured during the onboarding process. This uniquely identifies the project in the IBKR ecosystem.
1. Private encryption and signature keys (note: private, not public):
    - `IBIND_OAUTH1A_ENCRYPTION_KEY_FP`: The path to the private OAuth encryption key.
    - `IBIND_OAUTH1A_SIGNATURE_KEY_FP`: The path to the private OAuth signature key.
1. Access tokens from the portal:
    - `IBIND_OAUTH1A_ACCESS_TOKEN`: OAuth access token generated in the self-service portal.
    - `IBIND_OAUTH1A_ACCESS_TOKEN_SECRET`: OAuth access token secret generated in the self-service portal.
1. The [DH Prime](#acquiring_dh_prime) extracted in previous section of this documentation
    - `IBIND_OAUTH1A_DH_PRIME`: The hex representation of the Diffie-Hellman prime.

`IbkrClient` will automatically read these when constructed, no other setup is necessary.

```python
client = IbkrClient() # initializes OAuth from environment variables
```

### Constructor Parameters

Alternatively, all OAuth parameters can be specified as parameters to `IbkrClient`, although cautions is advised in order to avoid exposing these credentials in your code base:

```python
client = IbkrClient(
    use_oauth=True,
    oauth_config=OAuth1aConfig(
        access_token='my_access_token',
        access_token_secret='my_access_token_secret',
        consumer_key='my_consumer_key',
        dh_prime='my_dh_prime',
        encryption_key_fp='my_encryption_key_fp',
        signature_key_fp='my_signature_key_fp',
    )
)
```

Any parameters not specified programmatically will be read from environment variables.

----

Once correctly set up, you can utilise the `IbkrClient` class normally to communicate with the IBKR REST API:

```python
portfolio_accounts = client.portfolio_accounts().data
```

## <a name="advanced_oauth1a_configuration"></a> Advanced OAuth 1.0a Configuration

Once the `IbkrClient` class is set up correctly - whether though environment variables or constructor parameters - it will automatically handle the remaining responsibilities of establishing and maintaining an OAuth 1.0a authentication with IBKR servers. This includes:

* Changing the URL to IBKR OAuth 1.0a URL
* Generating a live session token and validating it
* Maintaining the connection active by repeatedly calling the `tickle` endpoint on an interval
* Registering a `SIGINT` and `SIGTERM` shutdown handler that will call `logout` endpoint upon program termination
* Calling `initialize_brokerage_session` endpoint in order to gain complete access to the IBKR API functionality

The following subsections discuss how each of these automated behaviours can be customised.

### OAuth 1.0a URL Customisation

When communicating with IBKR using OAuth 1.0a the client should direct all requests to a URL provided by IBKR, currently: `https://api.ibkr.com/v1/api/`. 

* You can change this default by modifying either `IBIND_OAUTH1A_REST_URL` env var or `OAuth1aConfig.oauth_rest_url` field.

### Generating Live Session Token

Once you are registered in the Self-Service portal, all authentication will begin with the `/live_session_token` endpoint. IBind will [generate][live_session_token], [validate][validate_live_session_token], store and use that token automatically for you. 

* Set the `IBIND_INIT_OAUTH` env var or the `OAuth1aConfig.init_oauth` field to `False` to alter this behaviour.
* This will skip the entire process of initialisation, allowing you to carry it out on your own.
* Disabling initialisation also disables automatically carrying out maintenance and shutdown handling.

### Maintaining The Connection

In order to maintain the connection active, [IBKR recommends][ibkr-tickle] calling the `tickle` endpoint every 60 seconds. IBind provides a class called `Tickler` which will carry this task out automatically. 

During initialisation `IbkrClient` will construct and start an instance of `Tickler`.

* Set the `IBIND_MAINTAIN_OAUTH` env var or the `OAuth1aConfig.maintain_oauth` field to `False` to alter this behaviour.
* This will skip the internal instantiation of `Tickler`, allowing you to either instantiate it yourself or call the `tickle` endpoint in your own fashion.
* This functionality will not be carried out automatically if you've disabled initialisation altogether. You can enable it manually by calling `IbkrClient.start_tickler()` method.

### Shutdown Handler

During initialisation, IBind registers a signal handler for `SIGINT` and `SIGTERM` signals in order to call the `logout` endpoint and optionally stop the `Tickler` if it is running.

* Set the `IBIND_SHUTDOWN_OAUTH` env var or the `OAuth1aConfig.shutdown_oauth` field to `False` to alter this behaviour.
* This will prevent registering the signal handler, allowing you to handle logging out and stopping the `Tickler` in your own fashion.
* This functionality will not be carried out automatically if you've disabled initialisation altogether. You can enable it manually by calling `IbkrClient.register_shutdown_handler()` method.

### Initializing Brokerage Session

The default session created using OAuth 1.0a authentication flow is considered 'uninitialized'. It allows you to access a limited scope of endpoints, however it will not cause any other currently logged in sessions to be closed - for example if you have TWS running with the same credentials. To fully utilize the API you need to [initialize the brokerage session][ibkr-initialize_brokerage_session] by calling `iserver/auth/ssodh/init` endpoint by using the `IbkrClient.initialize_brokerage_session()` method. Note that this will close any other currently logged in sessions.

When using the CP Gateway, the session established seems to always be initialised by default, however when using OAuth 1.0a `IbkrClient` will handle calling that endpoint for you.

* Set the `IBIND_INIT_BROKERAGE_SESSION` env var or the `OAuth1aConfig.init_brokerage_session` field to `False` to alter this behaviour.
* This will prevent `IbkrClient.initialize_brokerage_session()` method from being called, allowing you to use the session as uninitialized or to initialize it in your own fashion.
* This functionality will not be carried out automatically if you've disabled initialisation altogether. You can enable it manually by calling `IbkrClient.initialize_brokerage_session()` method.


## <a name="websockets_with_oauth1a"></a> WebSockets With OAuth 1.0a

Using WebSocket with OAuth1.0a requires an established OAuth 1.0a session. The `IbkrWsClient` will use an instance of `IbkrClient` to acquire the currently active session. 

* If you exclusively use environment variables to set OAuth 1.0a up, the `IbkrWsClient` will automatically create a valid `IbkrClient` class which should handle the session initialisation for you.
    ```python
    ibkr_ws_client = IbkrWsClient() # initializes OAuth from environment variables
    ```
* If you'd like to use constructor parameters, first create an instance of `IbkrClient` that has been correctly set up for OAuth 1.0a, then pass it as `ibkr_client` argument to `IbkrWsClient`. Additionally, you'll need to specify the `use_oauth` and `access_token` parameters.
    ```python
    ibkr_client = IbkrClient(use_oauth=True, oauth_config=OAuth1aConfig(...))
    ibkr_ws_client = IbkrWsClient(ibkr_client=ibkr_client, use_oauth=True, access_token='my_access_token')
    ```

When using OAuth 1.0a, the `IbkrWsClient` will also modify the URL to `wss://api.ibkr.com/v1/api/ws`, which you can customise by setting the `IBIND_OAUTH1A_WS_URL` env var.



[ibeam]: https://github.com/Voyz/ibeam
[ibkr-oauth1a]: https://www.interactivebrokers.com/campus/ibkr-api-page/cpapi-v1/#oauth-10a
[openssl]: https://openssl-library.org/
[live_session_token]: https://www.interactivebrokers.com/campus/ibkr-api-page/cpapi-v1/#lst
[validate_live_session_token]: https://www.interactivebrokers.com/campus/ibkr-api-page/cpapi-v1/#validate-lst
[ibkr-tickle]: https://www.interactivebrokers.com/campus/ibkr-api-page/cpapi-v1/#tickle
[ibkr-initialize_brokerage_session]: https://www.interactivebrokers.com/campus/ibkr-api-page/cpapi-v1/#ssodh-init