# API Signature

## API Key and Secret

A user can request API key and secret. Both are secure random string.

## Sign Request

Please do following steps to sign a request:

1. prepare a byte buffer as payload that will be signed.

2. put each lines into the buffer.

For a get request: `https://api.omegax.com/orders?id=12345&filter=byName`:

```
GET\n
api.omegax.com\n
/orders\n
filter=byName&id=12345\n
API-KEY: AbC123XyZ\n
API-SIGNATURE-METHOD: HmacSHA256\n
API-SIGNATURE-VERSION: 1\n
API-TIMESTAMP: 1234500000\n
```

For a post request, add the request body to the end if any:

```
POST\n
api.omegax.com\n
/orders\n
\n
API-KEY: AbC123XyZ\n
API-SIGNATURE-METHOD: HmacSHA256\n
API-SIGNATURE-VERSION: 1\n
API-TIMESTAMP: 1234500000\n
posted binary data...
```

Then calculate the HmacSHA256 using apiSecret as secret key:

```
signature = HmacSHA256(payload, apiSecret)
```

Add header `API-SIGNATURE: abc123ff0011...` as signature.

## NOTES

Request method: support `GET` or `POST`, all UPPERCASE.

Host name: all lowercase.

URI: case sensitive. NO `?` at end.

Parameters:

build a list like `['key1=value1', 'key2=value2', 'key3=xxx']`. sorted the list.

using `key1=value1&key2=value2`, both keys and values are case-sensitive. NOTE the value is original string NOT url-encoded.

NOTE: for POST request there is no parameters, and an EMPTY line MUST be added.

Headers:

The headers starts with `API-` must be included.

API-Key: `<your api-key>`, MUST;
API-Signature-Method: HmacSHA256. MUST be exactly `HmacSHA256`;
API-Signature-Version: 1. MUST be exactly `1`;
API-Timestamp: 123000000. MUST. The current timestamp in milliseconds;
API-Unique-ID: `any-unique-string`, optional, must be 1~40 chars of random string if provided. Suggest random UUID or timestamp + random number.

Header names are UPPERCASE when calculate hash. Header values are case-sensitive.

Each line ends with `\n`, NOT `\r\n`.

If a POST request has body, append the body at last, but NO `\n` after body.
