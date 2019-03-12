* Take advantage of the `set_invalid()` function when you need to easily enable/disable a component from rendering.
* When possible, handle string concatenation and string translations in your component. This makes the rendering cleaner.
* Use the Image component for all images rather than passing the source URL as a config item.
* Only pass config values that need to be rendered.