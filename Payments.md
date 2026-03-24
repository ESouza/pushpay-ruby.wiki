# Payments

Payments are **read-only** in the PushPay API. To initiate a payment, use [Anticipated Payments](Anticipated-Payments).

**Class:** `PushPay::Payment`
**Required scope:** `merchant:view_payments`

## Setup

```ruby
payments = PushPay::Payment.new
```

## Methods

### find(payment_token, merchant_key: nil)

Get a single payment by its token.

```ruby
payment = payments.find('abc123')

puts payment['paymentToken']
puts payment['status']           # "Success", "Failed", "Processing"
puts payment['amount']['amount'] # "50.00"
puts payment['amount']['currency'] # "USD"
puts payment['payer']['fullName']
puts payment['fund']['name']
puts payment['createdOn']
```

### list(merchant_key: nil, **params)

List payments for a merchant. Returns a paginated response.

```ruby
result = payments.list
result['items'].each do |payment|
  puts "#{payment['paymentToken']}: #{payment['amount']['amount']}"
end
```

**Filter parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `from` | String | Start date (ISO 8601) |
| `to` | String | End date (ISO 8601) |
| `createdFrom` | String | Created after date |
| `createdTo` | String | Created before date |
| `updatedFrom` | String | Updated after date |
| `updatedTo` | String | Updated before date |
| `status` | String | `Success`, `Failed`, `Processing` |
| `type` | String | `ACH`, `CreditCard`, `DepositedCheck`, `NzBankAccount`, `All` |
| `source` | String | `Mobile`, `Web`, `Recurring`, `Kiosk`, `VirtualTerminal`, `TextGiving`, `CheckDeposit`, `TransactionImport`, `BatchEntry` |
| `orderby` | String | e.g. `"createdOn ASC"` |
| `page` | Integer | Page number (0-indexed) |
| `pageSize` | Integer | Results per page (default: 25) |

```ruby
# Payments from January 2024
payments.list(from: '2024-01-01', to: '2024-01-31', status: 'Success')

# Page 2, 10 per page
payments.list(page: 1, pageSize: 10)
```

### list_for_organization(organization_key: nil, **params)

List payments across all merchants in an organization. Accepts the same filter parameters as `list`.

```ruby
result = payments.list_for_organization
```

## Response Structure

Payment responses follow the HAL+JSON format with `_links` for navigation:

```ruby
result = payments.list
puts result['page']       # 0
puts result['pageSize']   # 25
puts result['total']      # Total number of payments
puts result['totalPages'] # Total number of pages
puts result['items']      # Array of payment objects
```

## Overriding Merchant Key

All methods accept an optional `merchant_key:` to query a different merchant:

```ruby
payments.find('abc123', merchant_key: 'other_merchant_key')
payments.list(merchant_key: 'other_merchant_key', status: 'Success')
```
