# Controllers

## Webring::NavigationController

The Navigation controller is responsible for handling all webring navigation requests and redirecting users between member sites.

### Available Actions

- `next` - Redirects to the next member in the webring
- `previous` - Redirects to the previous member in the webring
- `random` - Redirects to a random member in the webring

### How to Use

To use the navigation controller in your webring implementation, you need to create navigation links that point to your application's navigation routes with the `source_member_uid` parameter:

```
https://your-app.com/webring/previous?source_member_uid=abc123...
https://your-app.com/webring/random?source_member_uid=abc123...
https://your-app.com/webring/next?source_member_uid=abc123...
```

### Customizing Navigation Behavior

You can create your own controller that inherits from the default navigation controller:

```ruby
# app/controllers/my_navigation_controller.rb
class MyNavigationController < Webring::NavigationController
  # Override methods and call super if needed
  def next
    # Your custom logic before default behavior
    super
  end

  def previous
    # Completely custom implementation
    @previous_member = Webring::Member.find_previous(params[:source_member_uid])
    redirect_to @previous_member.url, allow_other_host: true
  end
end
```

Then update your routes:

```ruby
# config/routes.rb
Rails.application.routes.draw do
  get 'webring/next', to: 'my_navigation#next'
  get 'webring/previous', to: 'my_navigation#previous'
  get 'webring/random', to: 'my_navigation#random'
end
```

## Webring::MembersController

The Members controller provides full CRUD functionality for managing webring members:

### Available Actions

- `index` - Lists all webring members
- `show` - Displays details for a specific member
- `new` - Form for creating a new member
- `create` - Creates a new webring member
- `edit` - Form for editing an existing member
- `update` - Updates an existing webring member
- `destroy` - Deletes a webring member

## Webring::WidgetController

The Widget controller serves a JavaScript widget that can be embedded on member sites.

- `show` - Serves the widget.js JavaScript file with proper CORS headers
