# Settlements

Settlements represent groups of payments that are deposited together into a bank account.

**Class:** `PushPay::Settlement`
**Required scope:** `merchant:view_payments`

## Setup

```ruby
settlements = PushPay::Settlement.new
```

## Methods

### find(settlement_key)

Get a specific settlement.

```ruby
settlement = settlements.find('settlement_key')

puts settlement['name']
puts settlement['totalAmount']
puts settlement['totalPayments']
puts settlement['type']                  # "ACH", "Credit Card"
puts settlement['estimatedDepositDate']
puts settlement['isReconciled']
```

### list(merchant_key: nil, **params)

List settlements for a merchant.

```ruby
result = settlements.list

result['items'].each do |s|
  puts "#{s['name']}: #{s['totalAmount']} (#{s['totalPayments']} payments)"
end
```

### list_for_organization(organization_key: nil, **params)

List settlements across an organization.

```ruby
result = settlements.list_for_organization
```

### payments(settlement_key, **params)

Get all payments within a settlement.

```ruby
result = settlements.payments('settlement_key')

result['items'].each do |payment|
  puts "#{payment['paymentToken']}: #{payment['amount']['amount']}"
end
```
