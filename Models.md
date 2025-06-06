## Webring::Member

The Member model is the core component of your webring, representing each site in the ring.

### Features

The Member model includes:

- **Validations** for presence and uniqueness of `url`, uniqueness of `name`, and presence and uniqueness of `uid`
- **Automatic generation** of unique UID (32-character hex string) for each member
- **Automatic population** of `name` from `url` if name is not provided

### Navigation Methods

The following navigation methods are provided by the [`Webring::Navigation`](Modules.md#webring-navigation) module:

- `find_next(source_member_uid)` - Finds the next member after the given UID
- `find_previous(source_member_uid)` - Finds the previous member before the given UID
- `find_random(source_member_uid: nil)` - Finds a random member, excluding the source member

### Example Usage

```ruby
# Creating a new member
member = Webring::Member.create(url: "https://example.com", name: "Example Site")

# Finding the next member
next_member = Webring::Member.find_next(member.uid)

# Finding the previous member
prev_member = Webring::Member.find_previous(member.uid)

# Finding a random member (excluding the current one)
random_member = Webring::Member.find_random(source_member_uid: member.uid)
```

## Webring::MembershipRequest

The MembershipRequest model handles requests from sites that want to join your webring.

### Features

The MembershipRequest model includes:

- **Validations** for presence and uniqueness of `url`, presence of `name`, presence of `description`, and presence of `callback_email`
- **Status tracking** with `pending`, `approved`, and `rejected` states
- **Association** with the Member model via `has_one :member`
- **Approval workflow** with methods from the `Webring::MembershipRequestActions` module

### Request Actions

The following action methods are provided by the `Webring::MembershipRequestActions` module:

- `approve!` - Approves the request and automatically creates a new Member with the request data
- `reject!` - Rejects the request without creating a Member

### Attributes

- `name` - The name of the site requesting to join
- `url` - The URL of the site (must be unique)
- `description` - A description of the site
- `callback_email` - Email for contacting the requester, how to use it is up to you
- `status` - The current status (pending, approved, or rejected)

### Example Usage

```ruby
# Creating a new membership request
request = Webring::MembershipRequest.create(
  name: "Example Site",
  url: "https://example.com",
  description: "A great site for the webring",
  callback_email: "admin@example.com"
)

# Checking status
request.pending?  # => true
request.approved? # => false
request.rejected? # => false

# Approving a request (creates a Member automatically)
request.approve!

# Rejecting a request
request.reject!

# Finding all pending requests
pending_requests = Webring::MembershipRequest.where(status: :pending)
```

### Integration with Member

When a membership request is approved, a new Member is automatically created with the data from the request:

```ruby
request = Webring::MembershipRequest.find(123)
request.approve!

# A new member has been created and linked to the request
member = request.member
```
