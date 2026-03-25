# Getting Started

## Installation

Add to your Gemfile:

```ruby
gem 'pushpay-ruby'
```

Then run:

```bash
bundle install
```

Or install directly:

```bash
gem install pushpay-ruby
```

## Your First API Call

### 1. Configure the gem

```ruby
require 'pushpay'

PushPay.configure do |config|
  config.client_id     = 'your_client_id'
  config.client_secret = 'your_client_secret'
  config.sandbox!  # Use sandbox environment for testing
end
```

### 2. Discover your merchants

Before making scoped API calls, you need your merchant key. Use `in_scope` to find the merchants your credentials can access:

```ruby
merchants = PushPay::Merchant.new
result = merchants.in_scope

result['items'].each do |merchant|
  puts "#{merchant['name']}: #{merchant['key']}"
end
```

### 3. Set your merchant key and make API calls

```ruby
PushPay.configuration.merchant_key = 'your_merchant_key_from_step_2'

payments = PushPay::Payment.new
result = payments.list
result['items'].each do |payment|
  puts "#{payment['paymentToken']}: #{payment['amount']}"
end
```

## Sandbox vs Production

For development and testing, always use the sandbox environment:

```ruby
PushPay.configure do |config|
  config.client_id     = 'your_sandbox_client_id'
  config.client_secret = 'your_sandbox_secret'
  config.sandbox!
end
```

This sets:
- API base URL to `https://sandbox-api.pushpay.io`
- Auth URL to `https://auth.pushpay.com/pushpay-sandbox/oauth/token`

For production, simply omit `sandbox!`:

```ruby
PushPay.configure do |config|
  config.client_id     = 'your_production_client_id'
  config.client_secret = 'your_production_secret'
end
```

## Test Credit Cards (Sandbox)

| Card Type | Number |
|-----------|--------|
| Visa | 4111111111111111 |
| Mastercard | 5431111111111111 |
| AmEx | 341111111111111 |
| Discover | 6011111111111117 |

ACH Routing Number: `999999992`
