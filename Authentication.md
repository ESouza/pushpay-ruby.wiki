# Authentication

## How It Works

The gem uses the **OAuth 2.0 Client Credentials** flow to authenticate with the PushPay API. This is handled automatically — you don't need to manage tokens yourself.

### Flow

1. On the first API call, the gem requests an access token from PushPay's auth server
2. Credentials are sent as a Base64-encoded `Authorization: Basic` header
3. PushPay returns an access token valid for **1 hour**
4. The token is cached and reused for subsequent requests
5. When the token expires, the gem automatically re-authenticates

### Auth Endpoints

| Environment | Token URL |
|-------------|-----------|
| Production | `https://auth.pushpay.com/pushpay/oauth/token` |
| Sandbox | `https://auth.pushpay.com/pushpay-sandbox/oauth/token` |

## Manual Authentication

You can trigger authentication explicitly if needed:

```ruby
client = PushPay.client
client.authenticate!

puts client.access_token
puts client.token_expires_at
```

## Token Expiration

Access tokens expire after 1 hour. The gem tracks expiration and automatically re-authenticates when needed. If a request returns a `401 Unauthorized`, the token is cleared and the next request will trigger a fresh authentication.

## Request Headers

Every authenticated API request includes:

```
Authorization: Bearer {access_token}
Accept: application/hal+json
```

POST/PUT/PATCH requests also include:

```
Content-Type: application/json
```
