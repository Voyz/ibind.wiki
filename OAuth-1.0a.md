# Feature not fully released, documentation in progress...

## Enabling OAuth 1.0a

### Prerequisites
1. An IBKR "Pro" account (there should be no explicit approval needed for basic OAuth access, see notes below)
2. A computer with the [openssl][openssl] command (available on nearly every Linux distribution, binaries for Windows are also available)
### OAuth 1.0a Setup
1. On your computer with the `openssl` command, run the following commands (the files that are created will be located in the directory you're running the commands from):
```
openssl genrsa -out private_signature.pem 2048
openssl rsa -in private_signature.pem -outform PEM -pubout -out public_signature.pem
openssl genrsa -out private_encryption.pem 2048
openssl rsa -in private_encryption.pem -outform PEM -pubout -out public_encryption.pem
openssl dhparam -out dhparam.pem 2048
```
2. Run this Python script to get the "DH Prime" needed for authentication (it should be a hex string that's around 616 characters):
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
3. Visit the IBKR OAuth setup page: https://ndcdyn.interactivebrokers.com/oauth/?loginType=1&action=OAUTH&clt=0#/configuration
4. Log in with your "Live" credentials (paper credentials won't work)
5. Read and accept the terms
6. You should now land on the OAuth setup page. It looks like this:
[screenshot]
The next steps instruct on what to do for each section.
7. Consumer Key: A 9 character string **you** choose (it will convert any alpha characters to upper-case, valid characters are 0-9, A-Z)
8. Click "Save Key"
9. Public Signing Key: Upload the `public_signature.pem` file generated in step 1
10. Public Encryption Key: Upload the `public_encryption.pem` file generated in step 1
11. Diffie-Hellman Parameters: Upload the `dhparam.pem` file generated in step 1
12. Click "Generate Token"
13. This will generate your "Access Token" and "Access Token Secret." Copy these tokens and store them somewhere safe; they will **not** re-appear when you revisit this page.
14. Click the toggle switch at the top of the page for "Enable OAuth Access"
15. It can take up to 24 hours for OAuth access to be established. [citation needed]
### Notes
- As noted on the [IBKR Web API documentation](https://www.interactivebrokers.com/campus/ibkr-api-page/web-api/#introduction-0):

> Much of the Web API's Trading functionality is offered to our clients without any approval process, and the available features are determined primarily by the capabilities of a client's username and account(s).
> However, many Account Management features are only suitable for clients with certain institutional account structures, and the specifics of their usage will vary according to many factors, such as the Interactive Brokers business entity that carries the client's account structure, or the type of accounts within that structure.
> Consequently, the majority of the Web API's Account Management functionality is not immediately available for client use without a review and approval by Interactive Brokers. We encourage our institutional clients to contact their Sales Representative for an introduction to this process and the considerations involved.

- If you lose your Access Token and/or Access Token Secret, you can regenerate new ones, but you'll need to update your variables if you do as they will have changed.

[openssl]: https://openssl-library.org/