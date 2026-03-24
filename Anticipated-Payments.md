# Anticipated Payments

Anticipated payments allow you to create a payment link that can be sent to a payer. Once the payer completes the payment, the anticipated payment transitions through states: `Unassociated` -> `Processing` -> `Completed` or `Failed`.

**Class:** `PushPay::AnticipatedPayment`
**Required scope:** `create_anticipated_payment`

## Setup

```ruby
anticipated = PushPay::AnticipatedPayment.new
```

## Methods

### create(params, merchant_key: nil)

Create a new anticipated payment. Returns the created resource with a payment link.

```ruby
result = anticipated.create({
  amount: '50.00',
  description: 'Monthly donation'
})

puts result['status']  # "Unassociated"
puts result['_links']  # Contains payment URL
```

### list(merchant_key: nil, **params)

List anticipated payments for a merchant.

```ruby
result = anticipated.list
result['items'].each do |ap|
  puts "#{ap['status']}: #{ap['amount']}"
end
```

## Payment States

| State | Description |
|-------|-------------|
| `Unassociated` | Created but not yet claimed by a payer |
| `Processing` | Payer has initiated the payment |
| `Completed` | Payment was successful |
| `Failed` | Payment failed |
| `UserCancelled` | Payer cancelled the payment |

## Webhook Integration

Subscribe to the `anticipated_payment_status_changed` event via [Webhooks](Webhooks) to be notified when an anticipated payment changes state.
