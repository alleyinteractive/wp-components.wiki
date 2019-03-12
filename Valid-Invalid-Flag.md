Every component has a public property `is_valid`. This is a flag to determine if the component has encountered a "fatal" error. Rather than returning `null`, we set this flag so that the component can be removed during the `to_array()` or render equivalent function. This approach allows us to preserve method chaining without using an `optional()` helper or similar functionality.

For invalid components, `-invalid` will be appended to the name to indicate that there was a fatal error and it should not be rendered. This approach allows us to still see the data in the endpoint for debugging purposes (and even create a fallback component if desired).

There are three helpers available,

`set_invalid()` - Set the `is_valid` flag to false.

`set_valid()` - Set the `is_valid` flag to true.

`has_error( $error_message )` - Set the `is_valid` flag to false and log the $error_message.