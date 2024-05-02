# Install 

Use `pip` to install IBind in your project.

```posh
pip install ibind
```

# Automate The Gateway
You need to have a running Java-based [Client Portal Gateway][gateway] in order to successfully communicate with the IBKR CP Web API. 

We recommend using [IBeam][ibeam] to automate and simplify starting the Gateway and keeping it alive. 

<p align="left">
    <a id="ibeam" href="https://github.com/Voyz/ibeam">
        <img src="https://github.com/Voyz/ibeam/blob/master/media/ibeam_logo.png" alt="IBeam logo" title="IBeam logo" width="300"/>
    </a>
</p>

[IBeam][ibeam] (the authentication tool) is also built and maintained by the authors of IBind (this Python client library), and the two projects are meant to support one another.

# Verify the Installation

Once you have an authenticated Gateway running, verify the IBind installation by running:

```python
from ibind import IbkrClient

print(IbkrClient().tickle())
```

----
#### Next

To get started, familiarise yourself with the [Basic Concepts][basic-concepts].

Above code snippet expects the Gateway URL to be the default `https://localhost:5000/v1/api/`, which may not be the case in your setup. You can learn more about configuring this and other settings in [IBind Configuration][ibind-configuration].

[gateway]: https://ibkrcampus.com/ibkr-api-page/cpapi-v1/#start-step-two-copyBtn
[ibeam]: https://github.com/Voyz/ibeam

[ibind-configuration]: https://github.com/Voyz/ibind/wiki/IBind-Configuration
[basic-concepts]: https://github.com/Voyz/ibind/wiki/Basic-Concepts