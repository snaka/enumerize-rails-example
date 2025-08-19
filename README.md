# Enumerize Rails Example

This repository contains sample projects for verifying behavior differences of the [enumerize](https://github.com/brainspec/enumerize) gem between Rails 7.1 and Rails 8.0, specifically focusing on bulk operations with Hash-based enums.

## Overview

This project demonstrates a critical issue with enumerize's Hash-based enums (where string keys map to integer values) when using bulk operations like `insert_all` and `upsert_all` in Rails 8.0. The issue does not occur in Rails 7.1.

## Directory Structure

```
.
├── rails71/    # Rails 7.1 verification application
├── rails80/    # Rails 8.0 verification application
└── README.md   # This file
```

## The Issue

When using enumerize with Hash-based enums (e.g., `{ active: 0, inactive: 1, suspended: 3 }`) stored in integer database columns, bulk operations fail to correctly save non-default values in Rails 8.0:

- Regular `create` operations work correctly
- `insert_all` and `upsert_all` operations fail to save the correct values
- String values like 'inactive' or 'suspended' are incorrectly saved as 'active' (the first enum value)
- Symbol array enums work correctly in both Rails versions

## Environment

### Rails 7.1
- Ruby version: 3.3.5
- Rails version: 7.1.5.2
- Enumerize version: 2.8.1

### Rails 8.0
- Ruby version: 3.3.5
- Rails version: 8.0.2
- Enumerize version: 2.8.1

## Setup

### Rails 7.1 Setup

```bash
cd rails71
bundle install
rails db:create
rails db:migrate
```

### Rails 8.0 Setup

```bash
cd rails80
bundle install
rails db:create
rails db:migrate
```

## Running Tests

### Rails 7.1
```bash
cd rails71
bundle exec rspec spec/models/user_enumerize_bulk_operations_spec.rb
```

### Rails 8.0
```bash
cd rails80
bundle exec rspec spec/models/user_enumerize_bulk_operations_spec.rb
```

## Test Cases

The test suite (`spec/models/user_enumerize_bulk_operations_spec.rb`) verifies the following:

### Enumerize Configuration
- Hash-based enum for `status` (maps strings to integers: active: 0, inactive: 1, suspended: 3)
- Symbol array enum for `role` (admin, manager, employee, intern)
- Symbol array enum for `hobbies` with multiple selection

### Regular Create Operations
- ✅ Correctly saves string values for Hash-based enum
- ✅ Correctly saves symbol values for Hash-based enum

### Bulk Insert Operations (`insert_all`)
- ❌ **FAILS in Rails 8.0**: String values for Hash-based enum are not saved correctly
- ❌ **FAILS in Rails 8.0**: Multiple different status values are not saved correctly
- ✅ Symbol array enum values work correctly

### Bulk Upsert Operations (`upsert_all`)
- ❌ **FAILS in Rails 8.0**: String values for Hash-based enum are not saved correctly
- ❌ **FAILS in Rails 8.0**: Updates to existing records do not work

### Workaround
- ✅ Using numeric values directly in bulk operations works as expected

## Example Failure

```ruby
# This should save status as 'inactive' (value: 1)
User.insert_all([{ name: 'Test', email: 'test@example.com', status: 'inactive' }])
user = User.find_by(email: 'test@example.com')

# Expected: 'inactive'
# Actual in Rails 8.0: 'active' (incorrectly defaults to first enum value)
user.status.to_s
```

## Workaround

Use numeric values directly in bulk operations:

```ruby
# Instead of: status: 'inactive'
# Use: status: 1
User.insert_all([{ name: 'Test', email: 'test@example.com', status: 1 }])
```

## Contributing

Please submit bug reports and improvement suggestions via Issues or Pull Requests.

## License

MIT
