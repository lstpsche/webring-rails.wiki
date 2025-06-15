# Controllers

Webring for Rails provides several controllers to handle different aspects of webring functionality. With the introduction of the `webring_routes` helper, setting up these controllers and their routes has become much simpler.

## Routing Configuration

### Using webring_routes Helper

The `webring_routes` helper method automatically configures all necessary routes for your webring controllers:

```ruby
# config/routes.rb
Rails.application.routes.draw do
  # Default setup - uses standard controllers
  webring_routes

  # Custom controllers
  webring_routes navigation: :custom_navigation, widget: :custom_widget

  # Skip certain components
  webring_routes skip_membership_requests: true, skip_metrics: true
end
```

This approach:
- **Simplifies configuration**: One line replaces dozens of route declarations
- **Ensures consistency**: All necessary routes are set up correctly
- **Supports customization**: Easy to specify custom controllers
- **Maintains compatibility**: Works with both generated and custom controllers

### Generated Routes

The `webring_routes` helper generates these routes:

| Route | Controller Action | Purpose |
|-------|------------------|---------|
| `GET /widget.js` | `webring/widget#show` | Serves the JavaScript widget |
| `GET /webring/next` | `webring/navigation#next` | Navigate to next site |
| `GET /webring/previous` | `webring/navigation#previous` | Navigate to previous site |
| `GET /webring/random` | `webring/navigation#random` | Navigate to random site |
| `POST /metrics/widget_fetched` | `metrics#widget_fetched` | Track widget usage |
| `GET /webring/membership_requests/new` | `webring/membership_requests#new` | New membership request form |
| `POST /webring/membership_requests` | `webring/membership_requests#create` | Create membership request |

### Custom Controller Integration

When you generate custom controllers, they automatically work with the `webring_routes` helper:

```bash
# Generate custom controllers
rails generate webring:navigation_controller
rails generate webring:custom_widget_controller

# Configure routes to use custom controllers
# config/routes.rb
webring_routes navigation: :custom_navigation, widget: :custom_widget
```

## Webring::NavigationController

The Navigation controller is responsible for handling all webring navigation requests and redirecting users between member sites. It includes built-in protection against navigation to disabled members.

### Available Actions

- `next` - Redirects to the next active member in the webring
- `previous` - Redirects to the previous active member in the webring
- `random` - Redirects to a random active member in the webring

### Status-Aware Navigation

The Navigation controller automatically filters navigation to only include active members:

- **Source member validation**: Verifies that the source member exists and has `active` status before processing navigation
- **Active members only**: All navigation actions only redirect to members with `active` status
- **Error handling**: Returns 404 responses when:
  - Source member is not found or disabled
  - No active members exist in the webring
  - Navigation target cannot be determined

### Request Validation

The controller includes several `before_action` callbacks for validation:

- `find_member` (for next/previous): Ensures the source member exists and is active
- `ensure_members_exist` (for random): Verifies at least one active member exists
- `check_member_exists` (for random): Validates the source member when provided

### How to Use

To use the navigation controller in your webring implementation, you need to create navigation links that point to your application's navigation routes with the `source_member_uid` parameter:

```
https://your-app.com/webring/next?source_member_uid=abc123...
https://your-app.com/webring/previous?source_member_uid=abc123...
https://your-app.com/webring/random?source_member_uid=abc123...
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

#### `index`
- **Route**: GET /webring/members
- **Parameters**: None
- **Logic**: Retrieves all members ordered by creation time (newest first)
- **View**: Renders `webring/members/index` view with `@members` containing all members

#### `show`
- **Route**: GET /webring/members/:id
- **Parameters**: `id` (member's UID)
- **Logic**: Finds the member by its UID
- **View**: Renders `webring/members/show` view with `@member` containing the found member

#### `new`
- **Route**: GET /webring/members/new
- **Parameters**: None
- **Logic**: Initializes a new empty Member object
- **View**: Renders `webring/members/new` view with `@member` containing the new member object

#### `create`
- **Route**: POST /webring/members
- **Parameters**: `member[name]`, `member[url]`, `member[status]`
- **Logic**: Creates a new member with the provided parameters
- **Result**:
  - On success: Redirects to `admin_panel_member_path(@member)` (member show page) with a success notice
  - On failure: Renders `webring/members/new` view with validation errors

#### `edit`
- **Route**: GET /webring/members/:id/edit
- **Parameters**: `id` (member's UID)
- **Logic**: Finds the member by its UID
- **View**: Renders `webring/members/edit` view with `@member` containing the found member

#### `update`
- **Route**: PATCH/PUT /webring/members/:id
- **Parameters**: `id` (member's UID), `member[name]`, `member[url]`, `member[status]`
- **Logic**: Updates the member with the provided parameters
- **Result**:
  - On success: Redirects to `admin_panel_member_path(@member)` (member show page) with a success notice
  - On failure: Renders `webring/members/edit` view with validation errors

#### `destroy`
- **Route**: DELETE /webring/members/:id
- **Parameters**: `id` (member's UID)
- **Logic**: Deletes the specified member from the database
- **Result**: Redirects to `admin_panel_members_url` (members index page) with a success notice

### View Integration

To use these views in your application, create the following files:

- `app/views/webring/members/index.html.erb` - List of all members
- `app/views/webring/members/show.html.erb` - Details for a single member
- `app/views/webring/members/new.html.erb` - Form for creating a new member
- `app/views/webring/members/edit.html.erb` - Form for editing a member
- `app/views/webring/members/_form.html.erb` - Shared form partial for new/edit

### Admin Panel Integration

For the admin panel routes to work correctly, add to your routes:

```ruby
# config/routes.rb
namespace :admin_panel do
  resources :members
end
```

## Webring::MembershipRequestsController

The MembershipRequests controller handles submission of requests to join the webring.

### Available Actions

#### `new`
- **Route**: GET /webring/membership_requests/new
- **Parameters**: None
- **Logic**: Initializes a new empty MembershipRequest object
> [!NOTE]
> You are responsible for creating the `webring/membership_requests/new.html.erb` view

#### `create`
- **Route**: POST /webring/membership_requests
- **Parameters**: `membership_request[name]`, `membership_request[url]`, `membership_request[callback_email]`, `membership_request[description]`
- **Logic**: Creates a new membership request with the provided parameters
- **Result**:
  - On success: Redirects to `root_path` with a success notice
  - On failure: Renders `webring/membership_requests/new` view with validation errors

### View Integration

You need to create the following view file:

- `app/views/webring/membership_requests/new.html.erb` - Form for submitting a membership request

This view should include a form that collects the required information:

```erb
<%= form_with(model: @membership_request, url: webring.membership_requests_path, local: true) do |form| %>
  <!-- Your form fields here -->
  <%= form.label :name %>
  <%= form.text_field :name %>

  <%= form.label :url %>
  <%= form.url_field :url %>

  <%= form.label :callback_email %>
  <%= form.email_field :callback_email %>

  <%= form.label :description %>
  <%= form.text_area :description %>

  <%= form.submit "Submit Request" %>
<% end %>
```

## Webring::WidgetController

The Widget controller serves a JavaScript widget that can be embedded on member sites.

### Available Actions

#### `show`
- **Route**: GET /widget.js
- **Format**: JavaScript (application/javascript)
- **Logic**: Serves the webring widget JavaScript with dynamic server-side customizations
- **CORS**: Configured with proper CORS headers for cross-domain embedding
- **Template replacement**: Replaces placeholders in the widget JavaScript with:
  - Custom logo SVG function
  - Default text configurations
  - Metrics tracking endpoint (if provided)

### Route Information

The widget is served at `/widget.js` (configured by the install generator, not at `/webring/widget.js`). This allows member sites to include the widget using:

```html
<script src='https://your-domain.com/widget.js' data-member-uid='MEMBER_UID'></script>
```

### Server-Side Customization Methods

The widget controller provides several methods that can be overridden for customization:

#### `logo_svg`
Returns the SVG markup for the widget logo. Must include `${width}`, `${height}`, and `${style}` placeholders for dynamic sizing.

#### `text_defaults`
Returns a hash defining default texts for widget elements:

```ruby
{
  prev: { default: 'Prev', enforced: false },
  random: { default: 'Random', enforced: false },
  next: { default: 'Next', enforced: false },
  widgetTitle: { default: 'Webring', enforced: false }
}
```

#### `widget_fetch_metrics_path`
Returns the path for widget usage metrics tracking. Returns `nil` by default (no tracking). Override to enable metrics:

```ruby
def widget_fetch_metrics_path
  '/webring/metrics/widget_fetched'
end
```

When a path is provided, the widget automatically sends POST requests with member UIDs to track usage.

### Customizing the Widget Controller

You can customize the widget by creating your own controller that inherits from the default widget controller:

```bash
# Generate a custom widget controller
rails generate webring:custom_widget_controller
```

This will create a `Webring::CustomWidgetController` class in your application with a template for logo customization, default texts customization, and metrics tracking.

```ruby
# app/controllers/webring/custom_widget_controller.rb
def logo_svg
  <<~HTML
    Add your custom logo SVG here
  HTML
end

def text_defaults
  {
    prev: { default: 'Prev', enforced: false },
    random: { default: 'Random', enforced: false },
    next: { default: 'Next', enforced: false },
    widgetTitle: { default: 'Webring', enforced: false }
  }
end

def widget_fetch_metrics_path
  '/webring/metrics/widget_fetched'
end
```

The generator will automatically update your routes to use the custom controller instead of the default one.

See the [Widget Customization](Widget#customizing-the-widget-controller) section for more details.
