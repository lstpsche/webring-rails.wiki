The Webring Widget is a key component that allows member sites to display a navigation interface for the webring.

## Widget.js

The widget.js file is a standalone JavaScript snippet that creates a navigation widget on member sites. It's designed to be easily embedded with a single script tag and offers various customization options.

## How to Use the Widget

To add the webring widget to a member's site, include the following code:

```html
<!-- Webring Widget -->
<script src='https://yourhub.com/webring/widget.js' data-member-uid='MEMBER_UID'></script>
<div id='webring-widget'></div>
<!-- End Webring Widget -->
```

Replace `https://yourhub.com` with your application's domain and `MEMBER_UID` with the member's unique identifier.

## Widget Customization Options

The widget can be customized through data attributes on the script tag:

### Widget Type (`data-widget-type`)

- `full`: Text, back button, random button, forward button (default)
- `no-text`: Back button, random button, forward button (no text)
- `two-way`: Back and forward buttons (no random)
- `one-way`: Forward button only
- `random-only`: Random button only

### Button Text (`data-button-text`)

- `true`: Show text labels on buttons (default)
- `false`: Show only symbols (no text)

### Styling (`data-styles`)

- `full`: Apply all styles (default)
- `layout`: Only layout styles, no visual design
- `none`: No styles applied

### Target Element (`data-target-id`)

- Sets a custom ID for the target container (default: `webring-widget`)

### Custom Text Options

- `data-prev-text`: Sets custom text for the "previous" button (default: "Prev")
- `data-random-text`: Sets custom text for the "random" button (default: "Random")
- `data-next-text`: Sets custom text for the "next" button (default: "Next")
- `data-widget-text`: Sets custom text for the widget title (default: "Webring")

## Example With All Options

```html
<script src='https://yourhub.com/widget.js'
        data-member-uid='MEMBER_UID'
        data-widget-type='full'
        data-button-text='true'
        data-styles='full'
        data-target-id='custom-widget-id'
        data-prev-text='Previous'
        data-random-text='Surprise Me'
        data-next-text='Forward'
        data-widget-text='My Webring'></script>
<div id='custom-widget-id'></div>
```

## Multiple Widgets on the Same Page

You can include multiple widgets on the same page by specifying different target IDs:

```html
<!-- First Widget -->
<script src='https://yourhub.com/widget.js'
        data-member-uid='MEMBER_UID'
        data-widget-type='full'
        data-target-id='webring-widget-1'></script>
<div id='webring-widget-1'></div>

<!-- Second Widget -->
<script src='https://yourhub.com/widget.js'
        data-member-uid='MEMBER_UID'
        data-widget-type='no-text'
        data-target-id='webring-widget-2'></script>
<div id='webring-widget-2'></div>
```

## Customizing the Widget Controller

The Webring Widget can be further customized on the server-side by creating a custom widget controller in your application.

### Logo Customization

The primary customization currently available is replacing the default widget logo with your own SVG:

1. Generate a custom widget controller:

```bash
rails generate webring:custom_widget_controller
```

2. This will create a new controller at `app/controllers/webring/custom_widget_controller.rb` with a template for logo customization (see [Custom Widget Controller](Controllers#customizing-the-widget-controller)):

3. Replace the SVG content with your own custom logo.

> [!IMPORTANT]
> Your custom SVG must include the `${width}`, `${height}`, and `${style}` placeholders which will be dynamically replaced when the widget is rendered. This will allow the widget to control the logo's dimensions and layout styling.

4. The generator will automatically update your routes to use the custom controller.

### Default Text Customization

You can also override the default texts used in the widget through your custom widget controller.

After generating your custom widget controller, you can override the `#text_defaults` method to customize the default texts:

```ruby
# app/controllers/webring/custom_widget_controller.rb
class Webring::CustomWidgetController < Webring::WidgetController
  # Provide default texts for the widget
  # Override this method to customize the default texts
  def text_defaults
    {
      prev: { default: 'Prev', enforced: false },
      random: { default: 'Random', enforced: false },
      next: { default: 'Next', enforced: false },
      widgetTitle: { default: 'Webring', enforced: false }
    }
  end
end
```

These default texts will be used when a member site doesn't specify custom text via data attributes.

If any entry is missing, the gem's default texts will be used for that entry.

> [!NOTE]
> The `enforced` flag is used to determine if the default text should be enforced over any client-side customization via data attributes. Meaning, if the `enforced` flag is `true`, the default text will be used even if the client-side customization is provided. Thus, making your customization webring-wide.
