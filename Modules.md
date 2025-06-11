## Webring::Navigation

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

### Status-Aware Navigation

The Navigation module automatically filters by member status, ensuring that only active members participate in webring navigation:

- **Active members only**: All navigation methods (`find_next`, `find_previous`, `find_random`) automatically scope to active members using the `active` scope
- **Disabled member protection**: Disabled members are completely excluded from webring navigation
- **Source member validation**: The navigation controller validates that the source member is active before processing navigation requests

#### Navigation Method Behavior

- `find_next(source_member_uid)`: Finds the next active member after the specified member. If no active source member is found, returns the first active member by creation time.
- `find_previous(source_member_uid)`: Finds the previous active member before the specified member. If no active source member is found, returns the last active member by creation time.
- `find_random(source_member_uid: nil)`: Finds a random active member, excluding the source member if provided. Uses efficient `exists?` checks to optimize performance.

#### Controller-Level Protection

The Navigation controller adds additional protection by:

- Using `before_action :find_member` to verify the source member exists and is active
- Checking member existence with `check_member_exists` for random navigation
- Ensuring at least one active member exists with `ensure_members_exist`
- Returning appropriate error responses (404) when no valid members are found

## Webring::MembershipRequestActions

The MembershipRequestActions module provides methods for handling membership request approval and rejection. It's designed to be included in models that handle membership requests.

### Key Features

- **Status management**: Updates the status of membership requests to `approved` or `rejected`
- **Member creation**: Automatically creates a new member when a request is `approved`
- **Association handling**: Manages the relationship between membership requests and members

### Available Methods

- `approve!`: Approves the membership request and creates a new member
  - Sets the status to `approved`
  - Creates a new Member with data from the request
  - Associates the new Member with the request

- `reject!`: Rejects the membership request
  - Sets the status to `rejected`
  - Does not create a new Member

### Usage in Models

The module is designed to be included in your membership request model:

```ruby
class YourMembershipRequest < ApplicationRecord
  include Webring::MembershipRequestActions

  # Your model code...
end
```

> [!NOTE]
> The MembershipRequestActions module assumes that the model has a `status` attribute (enum with `pending`, `approved`, `rejected` values) and appropriate status-related methods such as `pending?`, `approved?`, and `rejected?`.
