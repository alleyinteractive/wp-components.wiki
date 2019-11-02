## Social_Links
Sites often require a list of links to social media profiles. The easiest way to achieve this is by populating the `Social_Links` component with children `Social_Item` components.
```
( new \WP_Components\Social_Links() )
    ->append_children(
        [
            // Facebook
            ( new \WP_Components\Social_Item() )
                ->set_config( 'type', 'facebook' )
                ->set_config( 'url', 'https://www.facebook.com/example/' ),

            // Twitter
            ( new \WP_Components\Social_Item() )
                ->set_config( 'type', 'twitter' )
                ->set_config( 'url', 'https://twitter.com/examplle' ),
                
            //etc.
        ]
    )
    ->set_child_themes( [ 'social-item' => 'footer' ] ),
```