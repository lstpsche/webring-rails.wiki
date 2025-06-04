# Features

Webring for Rails provides the following features:

## Core Features

- **Complete Model-Controller structure** for managing webring members
  - [Member model](Models.md#user-content-webringmember) with UID generation and validation
  - [Navigation controller](Controllers.md#user-content-webringnavigationcontroller) for webring traversal
  - [Members controller](Controllers.md#user-content-webringmemberscontroller) with full CRUD functionality

- **Circular navigation system** between member websites
  - [Navigation module](Modules.md#user-content-webringnavigation) provides next/previous/random traversal
  - Secure redirections with `allow_other_host` support
  - Handles edge cases when members are added or removed

- **UID-based member identification** for security
  - 32-character hexadecimal unique identifiers
  - Prevents sequential ID enumeration attacks
  - Automatic generation for new members

- **[Embeddable JavaScript widget](Widget.md)** for easy member site integration
  - [Widget controller](Controllers.md#user-content-webringwidgetcontroller)
  - [Customizable appearance](Widget.md) and behavior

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
  rails generate webring:controller
  ```

See [Installation](Installation.md) for detailed setup instructions.

For development information and contributing to the gem, see [Development](Development.md).
