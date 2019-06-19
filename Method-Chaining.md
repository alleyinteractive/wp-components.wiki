Using the `callable` method, you can easily create a fork during a method chain. This means you can conditionally execute code _when_ you need it, rather than before the return statement begins.

### To date we've done this,
```
$hero_theme = 'default';
switch ( $this->post->post_type ) {
	case 'post':
		$hero_theme = 'jumbo';
		break;
	case 'page': 
		$hero_theme = 'overlay';
		break;
	default:
		break;
}

// Probably some other stuff, already making this difficult to follow since we're jumping around so much.
$vars = [];
$on = [];
$vars = [];

return [
	/**
	 * Hero component.
	 *
	 * This has 2 themes, jumbo and overlay.
	 */
	( new \WP_Components\Hero() )
		->set_theme( $hero_theme ) // Where the hell did this come from? I've already forgotten it was so long ago since I saw it.
		->get_config( 'theme_name' ),

	// More components.
];
```

### Now we can do this,
```
// While inside the return array.
return [
	/**
	 * Hero component.
	 *
	 * This has 2 themes, jumbo and overlay.
	 */
	( new \WP_Components\Hero() )

		/**
		 * Set the theme based on the post type.
		 * 
		 * (see how easy that is to follow?)
		*/
		->callable(
			function( $hero ) : \WP_Components\Hero {
				switch ( $this->post->post_type ) {
					case 'post':
						$hero->set_theme( 'jumbo' );
						break;
					case 'page': 
						$hero->set_theme( 'overlay' );
						break;
					default:
						break;
				}
				return $hero; // Return the component so the chain can continue.
			}
		)
		->get_config( 'theme_name' ), // I know exactly what happened, it's right ^

	// More components.
];
```

We've given ourselves a fork in the chain to whatever we'd like. The component we're chaining is in the anonymous function, so as long as we return we're good. We can still access the class with $this.