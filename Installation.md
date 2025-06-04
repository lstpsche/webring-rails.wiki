# Installation

> [!WARNING]
> We recommend installing the gem using the [Quick Start](#quick-start) method below, as it automatically sets up all necessary components and is the easiest way to get started.

## Quick Start {#quick-start}

Add this line to your application's Gemfile:

```ruby
gem 'webring_rails'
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
rails generate webring:controller

# Run migrations
rails db:migrate
```

## Manual Setup {#manual-setup}

If you prefer to set things up step by step:

1. Add the gem to your Gemfile:

```ruby
gem 'webring_rails'
```

2. Install the gem:

```bash
bundle install
```

3. Mount the engine in your routes:

```ruby
# config/routes.rb
Rails.application.routes.draw do
  mount Webring::Engine => "/webring"

  # Your other routes...
end
```

4. Create necessary migrations:

```bash
rails generate migration CreateWebringMembers uid:string name:string url:string
```

5. Configure your migration:

```ruby
class CreateWebringMembers < ActiveRecord::Migration[6.0]
  def change
    create_table :webring_members do |t|
      t.string :uid, null: false, index: { unique: true }
      t.string :name, null: false, index: { unique: true }
      t.string :url, null: false, index: { unique: true }

      t.timestamps
    end
  end
end
```

6. Run migrations:

```bash
rails db:migrate
```

## Setting Up Your Host Application

To properly integrate the webring in your host application:

```ruby
# config/routes.rb
root to: 'home#index'
```
