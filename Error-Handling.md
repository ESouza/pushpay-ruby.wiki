# Error Handling

## Error Hierarchy

All errors inherit from `PushPay::Error`, which inherits from `StandardError`.

```
StandardError
└── PushPay::Error
    ├── PushPay::ConfigurationError
    ├── PushPay::AuthenticationError
    └── PushPay::APIError
        ├── PushPay::ValidationError
        ├── PushPay::NotFoundError
        └── PushPay::RateLimitError
```

## Error Types

### ConfigurationError

Raised when required credentials (`client_id`, `client_secret`) are missing.

```ruby
begin
  PushPay.client
rescue PushPay::ConfigurationError => e
  puts e.message
  # => "Missing required credentials: client_id, client_secret"
end
```

### AuthenticationError

Raised when OAuth authentication fails (invalid credentials, expired token on retry).

```ruby
begin
  payments.list
rescue PushPay::AuthenticationError => e
  puts e.message
  # => "Failed to authenticate: 401 - Unauthorized"
end
```

### ValidationError (400, 422)

Raised when the API rejects your request due to invalid parameters. Includes a hash of field-level errors.

```ruby
begin
  funds.create({ name: '' })
rescue PushPay::ValidationError => e
  puts e.message       # => "Bad Request"
  puts e.status_code   # => 400
  puts e.errors        # => {"name" => ["is required"]}
end
```

### NotFoundError (404)

Raised when the requested resource doesn't exist.

```ruby
begin
  payments.find('nonexistent_token')
rescue PushPay::NotFoundError => e
  puts e.message     # => "Resource not found"
  puts e.status_code # => 404
end
```

### RateLimitError (429)

Raised when you exceed PushPay's rate limits. Includes a `retry_after` value indicating how long to wait.

```ruby
begin
  payments.list
rescue PushPay::RateLimitError => e
  puts e.retry_after # => "30" (seconds to wait)
  sleep e.retry_after.to_i
  retry
end
```

**PushPay Rate Limits:**

| Window | Limit |
|--------|-------|
| Per second | 10 |
| Per minute | 60 |
| Per hour | 500 |
| Per day | 5,000 |
| Per week | 10,000 |

### APIError (500+)

Raised for server errors and unexpected responses.

```ruby
begin
  payments.list
rescue PushPay::APIError => e
  puts e.message       # => "Server error"
  puts e.status_code   # => 500
  puts e.response_body # => Raw response body
end
```

## Catching All Errors

To catch any PushPay error:

```ruby
begin
  payments.list
rescue PushPay::Error => e
  puts "PushPay error: #{e.message}"
end
```

To catch only API-level errors (excludes configuration errors):

```ruby
begin
  payments.list
rescue PushPay::APIError => e
  puts "API error (#{e.status_code}): #{e.message}"
end
```
