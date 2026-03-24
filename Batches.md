# Batches

Batches represent groups of payments entered via check deposit or batch entry.

**Class:** `PushPay::Batch`
**Required scopes:** `merchant:view_payments`, `read`

## Setup

```ruby
batches = PushPay::Batch.new
```

## Methods

### find(batch_key, merchant_key: nil)

Get a specific batch.

```ruby
batch = batches.find('batch_key')

puts batch['name']
puts batch['status']         # "Open", "Validating", "ReadyToAllocate", "Completed", "Rejected"
puts batch['type']           # "CheckDeposit", "BatchEntry"
puts batch['totalPayments']
puts batch['totalAmount']
puts batch['createdOn']
puts batch['createdBy']
```

### list(merchant_key: nil, **params)

List batches for a merchant.

```ruby
result = batches.list

result['items'].each do |batch|
  puts "#{batch['name']}: #{batch['totalAmount']} (#{batch['status']})"
end
```

**Filter parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `name` | String | Filter by batch name |
| `type` | String | `CheckDeposit`, `BatchEntry` |
| `status` | String | `Open`, `Validating`, `ReadyToAllocate`, `Completed`, `Rejected` |
| `from` | String | Start date (ISO 8601) |
| `to` | String | End date (ISO 8601) |
| `orderBy` | String | e.g. `"createdOn ASC"` |
| `page` | Integer | Page number (0-indexed) |
| `pageSize` | Integer | Results per page |

### list_for_organization(organization_key: nil, **params)

List batches across an organization.

```ruby
result = batches.list_for_organization
```

### payments(batch_key, merchant_key: nil, **params)

Get all payments within a batch.

```ruby
result = batches.payments('batch_key')

result['items'].each do |payment|
  puts "#{payment['paymentToken']}: #{payment['amount']['amount']}"
end
```
