# Widget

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

### Button Text (`data-button-text`)

- `true`: Show text labels on buttons (default)
- `false`: Show only symbols (no text)

### Styling (`data-styles`)

- `full`: Apply all styles (default)
- `layout`: Only layout styles, no visual design
- `none`: No styles applied

### Target Element (`data-target-id`)

- Sets a custom ID for the target container (default: `webring-widget`)

## Example With All Options

```html
<script src='https://yourhub.com/webring/widget.js'
        data-member-uid='MEMBER_UID'
        data-widget-type='full'
        data-button-text='true'
        data-styles='full'
        data-target-id='custom-widget-id'></script>
<div id='custom-widget-id'></div>
```

## Multiple Widgets on the Same Page

You can include multiple widgets on the same page by specifying different target IDs:

```html
<!-- First Widget -->
<script src='https://yourhub.com/webring/widget.js'
        data-member-uid='MEMBER_UID'
        data-widget-type='full'
        data-target-id='webring-widget-1'></script>
<div id='webring-widget-1'></div>

<!-- Second Widget -->
<script src='https://yourhub.com/webring/widget.js'
        data-member-uid='MEMBER_UID'
        data-widget-type='no-text'
        data-target-id='webring-widget-2'></script>
<div id='webring-widget-2'></div>
```
