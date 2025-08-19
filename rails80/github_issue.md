## Bug: Hash-based enumerize with integer columns fails in Rails 8 bulk operations (insert_all/upsert_all)

### Description

When using enumerize with a Hash that maps string/symbol values to integers (for database storage), Rails 8's bulk operation methods (`insert_all` and `upsert_all`) fail to correctly save non-default values. The values always revert to the default value instead of the specified value.

This issue only affects:
- **Hash-based enumerize configurations** (e.g., `in: { active: 0, inactive: 1, suspended: 3 }`)
- **With integer database columns**
- **When using Rails 8 bulk operations** (`insert_all`, `upsert_all`)

Regular operations like `create`, `update`, and `save` work correctly. Symbol array-based enumerize configurations also work correctly with bulk operations.

### Environment

- Rails version: 8.0.1
- Enumerize version: Latest (from rubygems)
- Ruby version: (Please update with your Ruby version)
- Database: SQLite3 (reproduced with SQLite, but likely affects other databases)

### Steps to Reproduce

1. Create a model with Hash-based enumerize mapping to integer column:

```ruby
class User < ApplicationRecord
  extend Enumerize
  
  # Hash-based enum with integer values - problematic with bulk operations
  enumerize :status, in: {
    active: 0,
    inactive: 1,
    suspended: 3
  }, default: :active
end
```

2. Database schema:
```ruby
create_table "users", force: :cascade do |t|
  t.string "name"
  t.string "email"
  t.integer "status", default: 0
  # ...
end
```

3. Attempt bulk insert with non-default value:
```ruby
# This SHOULD create a user with status 'inactive' (value: 1)
User.insert_all([{
  name: 'Test User',
  email: 'test@example.com',
  status: 'inactive'  # or :inactive
}])

user = User.find_by(email: 'test@example.com')
puts user.status  # => "active" (WRONG! Should be "inactive")
```

4. Same issue with `upsert_all`:
```ruby
User.upsert_all([{
  name: 'Test User',
  email: 'test@example.com',
  status: 'suspended'
}], unique_by: :email)

user = User.find_by(email: 'test@example.com')
puts user.status  # => "active" (WRONG! Should be "suspended")
```

### Expected Behavior

- `insert_all` and `upsert_all` should correctly save the specified status value
- The user's status should be 'inactive' or 'suspended' as specified in the bulk operation

### Actual Behavior

- The status always defaults to 'active' (the default value) regardless of what was specified
- Only the default value gets saved in bulk operations

### Workaround

Using numeric values directly works:
```ruby
User.insert_all([{
  name: 'Test User',
  email: 'test@example.com',
  status: 1  # Using integer directly instead of 'inactive'
}])

user = User.find_by(email: 'test@example.com')
puts user.status  # => "inactive" (CORRECT)
```

### Analysis

The issue appears to be that enumerize is not properly transforming string/symbol values to their integer equivalents before Rails 8's bulk operations bypass the normal ActiveRecord callbacks and validations. This results in the string value being passed directly to the database, which likely gets coerced to 0 (the default), causing all values to become the default enum value.

### Test Case

Here's a complete RSpec test that demonstrates the issue:

```ruby
require 'rails_helper'

RSpec.describe User, type: :model do
  describe 'enumerize with bulk operations' do
    let(:user_data) do
      {
        name: 'Test User',
        email: 'test@example.com',
        status: 'inactive'
      }
    end

    it 'regular create works correctly' do
      user = User.create!(user_data)
      expect(user.status.to_s).to eq('inactive')  # ✅ PASSES
    end

    it 'insert_all fails to save correct status' do
      User.insert_all([user_data])
      user = User.find_by(email: user_data[:email])
      
      expect(user.status.to_s).to eq('inactive')  # ❌ FAILS - returns 'active'
    end

    it 'upsert_all fails to save correct status' do
      User.upsert_all([user_data], unique_by: :email)
      user = User.find_by(email: user_data[:email])
      
      expect(user.status.to_s).to eq('inactive')  # ❌ FAILS - returns 'active'
    end

    it 'workaround: using numeric values directly works' do
      User.insert_all([user_data.merge(status: 1)])
      user = User.find_by(email: user_data[:email])
      
      expect(user.status.to_s).to eq('inactive')  # ✅ PASSES
    end
  end
end
```

### Impact

This bug affects any Rails 8 application using:
- Enumerize with Hash-based configuration for integer columns
- Bulk insert/update operations for performance optimization
- Database migrations or data imports using `insert_all` or `upsert_all`

### Suggested Fix

Enumerize should hook into or provide compatibility with Rails 8's bulk operation methods to ensure that string/symbol values are properly converted to their integer equivalents before the bulk SQL is generated.

Possible approaches:
1. Override or hook into `insert_all`/`upsert_all` to transform enumerized values
2. Provide a helper method for bulk operations that handles the transformation
3. Document this limitation and provide official guidance on using numeric values for bulk operations

### Related Information

- This issue is specific to Rails 8 (may also affect Rails 7.x - not tested)
- Only affects Hash-based enumerize with integer mappings
- Symbol array-based enumerize works correctly with bulk operations
- Regular ActiveRecord operations (create, update, save) work correctly

Thank you for maintaining this excellent gem! Please let me know if you need any additional information or test cases.