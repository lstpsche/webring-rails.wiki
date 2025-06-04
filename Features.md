# Features

Webring for Rails provides the following features:

## Core Features

- **Complete MVC structure** for managing webring members
- **Circular navigation system** between member websites
- **UID-based member identification** for security
- **Embeddable JavaScript widget** for easy member site integration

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

## Customization

- **Customizable widget appearance** and behavior
- **Extensible architecture** for adding custom features
- **Multiple widget display options** for member sites
