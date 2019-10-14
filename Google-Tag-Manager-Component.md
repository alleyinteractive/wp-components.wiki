Component for integrating your site's Google Tag Manager container.

## Configuration
- The only required config value for this integration is your GTM container ID. We recommend you store your GTM container ID as a custom option in WordPress settings. The Irving GTM component will then generate the appropriate script tag to insert your container code.
- Additionally, `wp-components` will provide a handful of helper methods for inserting commonly-used data into your GTM `dataLayer`. Any data you need to provide to the `dataLayer` should be configured in an associative array in the `data_layer` config property. The helper functions include:
  - `get_title()` - Get the post title, if currently viewing a post.
  - `get_tags()` - Get an array of tags for the current post.
  - `get_post_id()` - Get ID of the current post.
  - `get_post_type()` - Get post type of the current post.
  - `get_authors()` - Get authors for the current post.

## Usage
Due to Irving being an isomorphically-rendered single-page app there are some nuances to be aware of when integrating GTM. Generally speaking, this means any tag normally triggered on "All Pages" will need to be switched to use a "History Change" trigger. Some additional notes:
- Any tag you create that only needs to be triggered once (one that inserts a new `<script>` tag, for example) can and probably should be left as-is. This is particularly the case for the above example of loading a new `<script>` tag. If you set such a tag to trigger on "History Change", it may end up inserting multiple copies of that script tag unnecessarily.
- Any tag that needs to receive data from the configured `dataLayer` will need to attach to a custom trigger called `irving.historyChange`. We have no way of ensuring up-to-date data from the `dataLayer` will be available on the built-in "History Change" event, hence the need for a custom event.