
This filter is documented in Post::transform() above.

## Auto-generated Example

```php
/**
 * This filter is documented in Post::transform() above.
 *
 * @param array   $record 
 * @param WP_Post $post 
 * @param array   $context 
 * @return array The filtered value.
 */
function my_atmosphere_transform_bsky_post_callback( array $record, WP_Post $post, array $context ) {
    // Your code here.
    return $record;
}
add_filter( 'atmosphere_transform_bsky_post', 'my_atmosphere_transform_bsky_post_callback', 10, 3 );
```

## Parameters

- *`array`* `$record` Bsky post record.
- *`WP_Post`* `$post` WordPress post.
- *`array`* `$context` Additional composition context. Keys:

## Files

- [includes/transformer/class-post.php:714](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/transformer/class-post.php#L714)
```php
\apply_filters(
			'atmosphere_transform_bsky_post',
			$record,
			$this->object,
			array(
				'strategy'        => $is_short ? 'short-form' : 'link-card',
				'thread_index'    => 0,
				'is_thread_reply' => false,
				'is_custom_text'  => $custom,
			)
		)
```

- [includes/transformer/class-post.php:3016](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/transformer/class-post.php#L3016)
```php
\apply_filters( 'atmosphere_transform_bsky_post', $record, $this->object, $context )
```

- [includes/transformer/class-post.php:3083](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/transformer/class-post.php#L3083)
```php
\apply_filters(
			'atmosphere_transform_bsky_post',
			$record,
			$this->object,
			array(
				'strategy'        => 'link-card',
				'thread_index'    => 0,
				'is_thread_reply' => false,
				'is_custom_text'  => false,
			)
		)
```



[← All Hooks](Hooks)
