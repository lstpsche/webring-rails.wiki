Webring for Rails provides the following features:

## Core Features

- **Complete Model-Controller structure** for managing webring members
  - [Member model](Models#webringmember) with UID generation and validation
  - [Navigation controller](Controllers#webringnavigationcontroller) for webring traversal
  - [Members controller](Controllers#webringmemberscontroller) with full CRUD functionality
  - **Status management** with `active` and `disabled` states for member control

- **Circular navigation system** between member websites
  - [Navigation module](Modules#webringnavigation) provides next/previous/random traversal
  - **Status-aware navigation** that automatically excludes disabled members
  - Secure redirections with `allow_other_host` support
  - Handles edge cases when members are added or removed

- **UID-based member identification** for security
  - 32-character hexadecimal unique identifiers
  - Prevents sequential ID enumeration attacks
  - Automatic generation for new members

- **Member status management** for webring administration
  - `active` and `disabled` status states
  - Easy toggling between states using enum methods
  - Status tracking in database with proper defaults

- **[Embeddable JavaScript widget](Widget)** for easy member site integration
  - [Widget controller](Controllers#webringwidgetcontroller)
  - [Customizable appearance](Widget) and behavior
  - [Server-side customization](Widget#customizing-the-widget-controller) including logo replacement

- **Optional membership request system**
  - [MembershipRequest model](Models#webringmembershiprequest) for handling join requests
  - [MembershipRequests controller](Controllers#webringmembershiprequestscontroller) for submitting requests
  - Simple approval workflow for managing new members

## Generators

WebringRails provides several generators to help you set up webring functionality in your application:

- **Installation Generator**: Mounts the Webring engine in your routes.rb
  ```bash
  rails generate webring:install
  ```

- **Member Model Generator**: Creates the Webring::Member model with necessary fields
  ```bash
  rails generate webring:member
  ```

- **Navigation Controller Generator**: Creates the navigation controller with navigation actions
  ```bash
  rails generate webring:navigation_controller
  ```

- **Membership Request Generator**: Creates the MembershipRequest model for handling join requests
  ```bash
  rails generate webring:membership_request
  ```

- **Membership Requests Controller Generator**: Creates the controller for handling membership requests
  ```bash
  rails generate webring:membership_requests_controller
  ```

- **Custom Widget Controller Generator**: Creates a controller for customizing the webring widget and updates the routes to use the custom widget controller
  ```bash
  rails generate webring:custom_widget_controller
  ```

See [Installation](Installation) for detailed setup instructions.

For development information and contributing to the gem, see [Development](Development).
