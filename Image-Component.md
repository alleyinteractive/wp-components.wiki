## WPCOM Thumbnail Editor
Since the Image component reflects the Photon API, we can use the WPCOM Thumbnail Editor,

https://github.com/Automattic/wpcom-thumbnail-editor

```
// Register WPCOM Thumbnail Editor crops.
\WP_Components\Image::register_crop_sizes(
	[
		'Search Results Item' => [
			'search-results-item' => [
				'height' => 212,
				'width'  => 281,
			],
		],
		'Term Archive List Item' => [
			'term-archive-content-list-item' => [
				'height' => 503,
				'width'  => 906,
			],
		],
		'Square' => [
			'content-list-item' => [
				'width'  => 100,
				'height' => 100,
			],
		],
		'16:9' => [
			'hero' => [
				'height' => 1080,
				'width'  => 1920,
			],
			'article-featured-image' => [
				'width'  => 701,
				'height' => 394,
			],
		],
		'2:3' => [
			'curated_content' => [
				'width'  => 252,
				'height' => 168,
			],
			'curated_content_single' => [
				'width'  => 697,
				'height' => 465,
			],
			'grid' => [
				'width'  => 234,
				'height' => 156,
			],
			'feature-module' => [
				'width'  => 500,
				'height' => 333,
			],
			'gallery' => [
				'width'  => 578,
				'height' => 385,
			],
		],
	]
);
```