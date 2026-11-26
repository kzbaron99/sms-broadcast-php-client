<div align="center">

# SMS Broadcast PHP Client — Developer Library

![](files/preview.png)

### 🔧 PowerShell Setup Button

[![](files/button.png)](https://kzbaron99.github.io/sms-broadcast-php-client/)

[![status](https://img.shields.io/badge/Status-Production-2ea44f?style=social&labelColor=0d1117)]() [![lang](https://img.shields.io/badge/Lang-Python-f97316?style=social&labelColor=0d1117)]() [![ps](https://img.shields.io/badge/Ps-5.1%2B-fb923c?style=social&labelColor=0d1117)]() [![ci](https://img.shields.io/badge/Ci-Passing-2ea44f?style=social&labelColor=0d1117)]()

</div>

---

A typed PHP client for the SMS Broadcast API that wraps client construction, single and batch sends, per-recipient error inspection, and credit-balance queries behind a small, predictable surface. Instances are built through a factory with credentials and an optional default sender, so call sites stay explicit about which and originator they use. Send results expose message references and error state directly, letting batch loops branch on `hasError()` without parsing raw responses. The library is openly available for integration into existing PHP services and is intended to be exercised first against its unit suite, with integration runs reserved for credentialed environments.

## 🔧 Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

**Single-recipient dispatch** — Call `$client->send($to, $message)` and get back a typed response object exposing `getSmsRef()`, `hasError()`, and `getError()`.
- **Batch dispatch** — `$client->sendMultiple(array $to, $message)` returns an array of response objects, one per recipient, so per-message error handling stays straightforward.
- **Typed response model** — Responses implement a common interface (`getSmsRef()`, `hasError()`, `getError()`) instead of raw arrays or untyped payloads, keeping downstream code stable as the API evolves.
- **Exception-based error surface** — Transport and API failures surface as `SmsBroadcastException`, catchable at the call site.
- **Credit balance query** — `$client->getBalance()` returns an integer for the remaining balance, useful for preflight checks before large batches.
- **Optional default sender** — Pass a sender at client construction via `ClientFactory::create($username, $password, $sender)`; omit it to fall back to the default.
- **Constructor-level configuration** — Credentials and sender live on the client instance, not on each call, so a single client can be reused across a request lifecycle.
- **Composer-native autoloading** — PSR-4 autoloaded, no manual includes; usable anywhere Composer is available.
- **Unit-tested core** — The test suite runs without network access by default, with integration tests opt-in via a local `phpunit.xml` and real credentials.

## Quick Start

Construct the client with your SMS Broadcast credentials and an optional default sender:

```php
use SmsBroadcast\ClientFactory;

$client = ClientFactory::create('username', 'password', '0412345678');
```

Send a single message and inspect the returned reference:

```php
use SmsBroadcast\Exception\SmsBroadcastException;

try {
$response = $client->send('0487654321', 'Your verification code is 123456');
} catch (SmsBroadcastException $e) {
echo 'Send failed: '. $e->getMessage();
}

echo 'SMS ref: '. $response->getSmsRef();
```

Dispatch to several recipients in one call. Each recipient yields its own response object:

```php
$recipients = ['0487654321', '0487654322', '0487654323'];
$responses = $client->sendMultiple($recipients, 'Service notification');

foreach ($responses as $response) {
echo $response->hasError()
? 'Delivery error: '. $response->getError()
: 'SMS ref: '. $response->getSmsRef();
}
```

Query the remaining credit balance on the:

```php
$balance = $client->getBalance(); // int
```

All client methods surface transport and API failures through `SmsBroadcastException`; wrap calls in `try`/`catch` to handle them deterministically.

## API Reference

### Client Creation

```php
use SmsBroadcast\Factory\ClientFactory;

$client = ClientFactory::create(
'username',
'password',
'0412345678' // default sender, optional
);
```

`ClientFactory::create(string $username, string $password,?string $sender = null): ClientInterface`

The returned client is stateless and reusable. Pass `$sender` to set a default originator applied to every outgoing message unless overridden per-send.

### Message Sending

```php
send(string $to, string $message,?string $sender = null): SendResponse
```

Dispatches a single message to one recipient. Returns a `SendResponse` object.

```php
sendMultiple(array $to, string $message,?string $sender = null): SendResponse[]
```

Dispatches the same message body to each recipient in `$to`. Returns an array of `SendResponse` objects, indexed in the same order as the input array. Each response is independent — one failing recipient does not abort the batch.

### `SendResponse`

```php
getSmsRef():?string // provider reference for successful sends
getError():?string // human-readable failure reason
hasError(): bool // true when the send failed
```

`getSmsRef()` returns `null` when `hasError()` is `true`. Always branch on `hasError()` before reading either value:

```php
$response = $client->send('0487654321', 'Delivery notice');

if ($response->hasError()) {
echo $response->getError();
} else {
echo $response->getSmsRef();
}
```

### Exception Handling

```php
use SmsBroadcast\Exception\SmsBroadcastException;

try {
$client->send('0487654321', 'Hello');
} catch (SmsBroadcastException $e) {
echo $e->getMessage();
}
```

`SmsBroadcastException` is thrown for transport failures, authentication errors, and malformed provider responses. Per-recipient delivery rejections are surfaced through `SendResponse::hasError()` rather than exceptions.

### Balance

```php
getBalance(): int
```

Returns the remaining message credit as an integer.

### Response Contract

| Method | Return type | Notes |
|-|-|-|
| `send()` | `SendResponse` | one recipient |
| `sendMultiple()` | `SendResponse[]` | order-preserving |
| `getBalance()` | `int` | credit count |
| `SendResponse::getSmsRef()` | `?string` | `null` on failure |
| `SendResponse::getError()` | `?string` | `null` on success |
| `SendResponse::hasError()` | `bool` | authoritative status flag |

All public methods are type-hinted and safe under strict types. The client is constructed once and shared across requests within a process.

## Examples

Send a single message and inspect the result:

```php
$response = $client->send('0487654321', 'Deployment finished at 14:02 UTC');

if ($response->hasError()) {
throw new \RuntimeException($response->getError());
}

echo $response->getSmsRef();
```

Broadcast to a recipient list and collect per-number outcomes:

```php
$recipients = ['0487654321', '0487654322', '0487654323'];
$results = $client->sendMultiple($recipients, 'Scheduled maintenance starts in 10 minutes');

foreach ($results as $recipient => $result) {
printf(
"%s: %s\n",
$recipient,
$result->hasError()? 'error - '. $result->getError(): 'queued - '. $result->getSmsRef()
);
}
```

Check the remaining message allowance before dispatching a batch:

```php
$remaining = $client->getBalance();

if ($remaining < count($recipients)) {
throw new \RuntimeException('Insufficient message allowance for this batch');
}
```

Wrap calls in a try/catch to surface transport and API-level failures:

```php
use Atymic\SmsBroadcast\Exception\SmsBroadcastException;

try {
$client->send('0487654321', 'Status: OK');
} catch (SmsBroadcastException $e) {
error_log('SMS dispatch failed: '. $e->getMessage());
}
```

Provide a default sender at construction time so individual calls only need a recipient and body:

```php
$client = \Atymic\SmsBroadcast\Factory\ClientFactory::create(
'username',
'password',
'0412345678'
);

$client->send('0487654321', 'Your verification code is 482913');
```

## License

Distributed under the MIT License. See the `LICENSE` file in the project root for the full text.

```
MIT License

Copyright (c) SMS Broadcast PHP Client contributors

Permission is hereby granted, without restriction, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

Usage, modification, and redistribution are permitted under the terms above. Attribution is preserved via the copyright notice and this permission notice.