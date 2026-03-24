# Recurring Payments

View recurring payment schedules and their linked payments.

**Class:** `PushPay::RecurringPayment`
**Required scope:** `merchant:view_recurring_payments`

## Setup

```ruby
recurring = PushPay::RecurringPayment.new
```

## Methods

### find(payment_token, merchant_key: nil)

Get a single recurring payment schedule by token.

```ruby
schedule = recurring.find('rp_abc123')

puts schedule['paymentToken']
puts schedule['status']
puts schedule['amount']['amount']
puts schedule['frequency']
puts schedule['nextPaymentDate']
```

### list(merchant_key: nil, **params)

List recurring payment schedules for a merchant.

```ruby
result = recurring.list
result['items'].each do |schedule|
  puts "#{schedule['paymentToken']}: #{schedule['amount']['amount']} (#{schedule['frequency']})"
end
```

**Filter parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `page` | Integer | Page number (0-indexed) |
| `pageSize` | Integer | Results per page (default: 25) |

### list_for_organization(organization_key: nil, **params)

List recurring payments across all merchants in an organization.

```ruby
result = recurring.list_for_organization
```

### payments(payment_token, merchant_key: nil, **params)

List individual payments that have been generated from a recurring schedule.

```ruby
result = recurring.payments('rp_abc123')
result['items'].each do |payment|
  puts "#{payment['createdOn']}: #{payment['amount']['amount']} - #{payment['status']}"
end
```
