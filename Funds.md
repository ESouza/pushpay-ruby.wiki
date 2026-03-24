# Funds

Funds represent giving categories (e.g., "Tithes", "Missions", "Building Fund"). This is the only resource with full CRUD support.

**Class:** `PushPay::Fund`
**Required scopes:** `read` (list/find), `organization:manage_funds` (create/update/delete)

## Setup

```ruby
funds = PushPay::Fund.new
```

## Methods

### find(fund_key, organization_key: nil)

Get a specific fund.

```ruby
fund = funds.find('fund_key_here')

puts fund['name']
puts fund['code']
puts fund['taxDeductible']  # true/false
puts fund['status']         # "Open", "Closed"
puts fund['notes']
```

### list(merchant_key: nil, **params)

List funds for a merchant.

```ruby
result = funds.list

result['items'].each do |fund|
  puts "#{fund['name']} (#{fund['status']})"
end
```

### list_for_organization(organization_key: nil, **params)

List funds for an organization.

```ruby
result = funds.list_for_organization
```

### create(params, organization_key: nil)

Create a new fund.

```ruby
fund = funds.create({
  name: 'Missions',
  code: 'MISS',
  taxDeductible: true,
  notes: 'International missions fund'
})
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `name` | String | Yes | Fund display name |
| `code` | String | No | Short code for accounting |
| `taxDeductible` | Boolean | No | Whether donations are tax-deductible |
| `notes` | String | No | Internal notes |

### update(fund_key, params, organization_key: nil)

Update an existing fund.

```ruby
funds.update('fund_key', {
  name: 'Global Missions',
  notes: 'Updated description'
})
```

### update_status(fund_key, params, organization_key: nil)

Change a fund's status (open or close it). Uses PATCH.

```ruby
# Close a fund
funds.update_status('fund_key', { status: 'Closed' })

# Reopen a fund
funds.update_status('fund_key', { status: 'Open' })
```

### delete(fund_key, organization_key: nil)

Delete a fund.

```ruby
funds.delete('fund_key')
```
