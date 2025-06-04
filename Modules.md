# Modules

## Webring::Navigation {#navigation-module}

The Navigation module provides methods for navigating through members in a webring pattern. It's designed to be extended by models that act as webring members.

### Key Features

- **Webring-style navigation**: Implements the circular navigation pattern typical of webrings
- **UID-based member identification**: Uses unique identifiers instead of numeric IDs for security
- **Creation time ordering**: Uses `created_at` timestamps to determine the sequence of members
- **Edge case handling**: Properly handles wraparound at the beginning and end of the ring

### Available Methods

- `find_next(source_member_uid)`: Finds the next member in the ring after the specified member
  - If the source member is the last in the ring, it returns the first member
  - Uses creation time for navigation ordering

- `find_previous(source_member_uid)`: Finds the previous member in the ring before the specified member
  - If the source member is the first in the ring, it returns the last member
  - Uses creation time for navigation ordering

- `find_random(source_member_uid: nil)`: Finds a random member in the ring
  - If a source member UID is provided, it excludes that member from the selection
  - If the source member is the only one in the ring, it returns that same member

### Usage in Models

The module is designed to be extended in your model:

```ruby
class YourMember < ApplicationRecord
  extend Webring::Navigation

  # Your model code...
end
```

### Customizing Navigation Behavior

You can override the default navigation behavior by creating your own module:

```ruby
module YourApp
  module CustomNavigation
    include Webring::Navigation

    # Override methods as needed
    def find_next(source_member_uid)
      # Custom implementation for finding the next member
      source_member = find_by(uid: source_member_uid)
      return order(:name).first unless source_member

      where('name > ?', source_member.name)
        .order(:name)
        .first || order(:name).first
    end
  end
end
```

Then apply your custom navigation module to your model:

```ruby
class YourMember < ApplicationRecord
  extend YourApp::CustomNavigation

  # Your model code...
end
```

**Note**: The Navigation module requires models to have `uid` and `created_at` columns for its default implementation.
