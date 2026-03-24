# Webhooks

Subscribe to events from PushPay to receive real-time notifications.

**Class:** `PushPay::Webhook`
**Required scope:** `merchant:manage_webhooks`

> **Important:** PushPay does not guarantee webhook delivery and will not retry failed deliveries. Always combine webhooks with polling for critical workflows.

## Setup

```ruby
webhooks = PushPay::Webhook.new
```

## Methods

### find(webhook_token, merchant_key: nil)

Get a specific webhook subscription.

```ruby
webhook = webhooks.find('webhook_token')

puts webhook['token']
puts webhook['target']      # Your endpoint URL
puts webhook['eventTypes']  # Array of subscribed events
```

### list(merchant_key: nil, **params)

List all webhook subscriptions for a merchant.

```ruby
result = webhooks.list

result['items'].each do |wh|
  puts "#{wh['token']}: #{wh['target']} (#{wh['eventTypes'].join(', ')})"
end
```

### create(params, merchant_key: nil)

Create a new webhook subscription.

```ruby
webhook = webhooks.create({
  target: 'https://yourapp.com/webhooks/pushpay',
  eventTypes: ['payment_created', 'payment_updated']
})

puts webhook['token']  # Save this to manage the webhook later
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `target` | String | Yes | HTTPS URL to receive webhook payloads |
| `eventTypes` | Array | Yes | Events to subscribe to |

### update(webhook_token, params, merchant_key: nil)

Update an existing webhook.

```ruby
webhooks.update('webhook_token', {
  target: 'https://yourapp.com/webhooks/v2',
  eventTypes: ['payment_created', 'payment_updated', 'anticipated_payment_status_changed']
})
```

### delete(webhook_token, merchant_key: nil)

Delete a webhook subscription.

```ruby
webhooks.delete('webhook_token')
```

## Event Types

| Event | Description |
|-------|-------------|
| `payment_created` | A new payment was created |
| `payment_updated` | A payment was updated |
| `anticipated_payment_status_changed` | An anticipated payment changed state |

## Handling Webhooks

PushPay sends a POST request to your `target` URL with a JSON payload. Your endpoint should return a `200` status code to acknowledge receipt.

```ruby
# Example Sinatra endpoint
post '/webhooks/pushpay' do
  payload = JSON.parse(request.body.read)

  case payload['eventType']
  when 'payment_created'
    handle_new_payment(payload)
  when 'payment_updated'
    handle_updated_payment(payload)
  end

  status 200
end
```
