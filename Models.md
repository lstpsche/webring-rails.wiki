# Models

## Webring::Member {#member-model}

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
