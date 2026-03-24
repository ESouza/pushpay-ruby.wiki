# Organizations

Organizations are the top-level entity in PushPay that contain one or more merchants.

**Class:** `PushPay::Organization`
**Required scope:** `read`

## Setup

```ruby
orgs = PushPay::Organization.new
```

## Methods

### find(organization_key)

Get a specific organization by key.

```ruby
org = orgs.find('org_key_here')

puts org['name']
puts org['key']
puts org['status']
```

### search(**params)

Search organizations.

```ruby
result = orgs.search(name: 'Bethel')
```

### in_scope(**params)

List organizations accessible to your API credentials.

```ruby
result = orgs.in_scope

result['items'].each do |org|
  puts "#{org['name']}: #{org['key']}"
end
```

### campuses(organization_key: nil, **params)

List campuses for an organization. Uses the configured `organization_key` by default.

```ruby
result = orgs.campuses

result['items'].each do |campus|
  puts "#{campus['name']}: #{campus['key']}"
end
```

### merchant_listings(organization_key: nil, **params)

List merchant listings for an organization.

```ruby
result = orgs.merchant_listings
```
