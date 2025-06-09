> [!WARNING]
> We recommend installing the gem using the [Step-by-Step Guide](#step-by-step-guide) below, as it automatically sets up all necessary components and is the easiest way to get started.

## Step-by-Step Guide

Add this line to your application's Gemfile:

```ruby
gem 'webring-rails'
```

Run:

```bash
# Install the gem
bundle install

# Run the installation generator
rails generate webring:install

# Create the member model and migrations
rails generate webring:member

# Create the navigation controller
rails generate webring:navigation_controller
```

### Optional Features

```bash
# Enable the membership request system
rails generate webring:membership_request

# Add membership request controller and routes
rails generate webring:membership_requests_controller
```

Finally, run the migrations:

```bash
rails db:migrate
```
