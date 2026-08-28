
Filters the app.bsky.feed.threadgate record before publishing.

Filters that return a non-array fall back to the pre-filter
record.

## Auto-generated Example

```php
/**
 * Filters the app.bsky.feed.threadgate record before publishing.
 * 
 * Filters that return a non-array fall back to the pre-filter
 * record.
 *
 * @param array   $record 
 * @param WP_Post $post 
 * @return array The filtered value.
 */
function my_atmosphere_transform_threadgate_callback( array $record, WP_Post $post ) {
    // Your code here.
    return $record;
}
add_filter( 'atmosphere_transform_threadgate', 'my_atmosphere_transform_threadgate_callback', 10, 2 );
```

## Parameters

- *`array`* `$record` Threadgate record.
- *`WP_Post`* `$post` WordPress post.

## Files

- [includes/transformer/class-threadgate.php:190](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/transformer/class-threadgate.php#L190)
```php
\apply_filters( 'atmosphere_transform_threadgate', $record, $this->object )
```



[← All Hooks](Hooks)
