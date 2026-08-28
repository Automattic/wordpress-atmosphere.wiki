
Filters whether a companion Bluesky feed post is published alongside the
site.standard.document record.

Return false to publish documents only. Forward-only: it does not remove
Bluesky posts published before it was enabled.

## Auto-generated Example

```php
/**
 * Filters whether a companion Bluesky feed post is published alongside the
 * site.standard.document record.
 * 
 * Return false to publish documents only. Forward-only: it does not remove
 * Bluesky posts published before it was enabled.
 *
 * @param bool    $enabled 
 * @param WP_Post $post 
 * @return bool The filtered value.
 */
function my_atmosphere_should_publish_bluesky_post_callback( bool $enabled, WP_Post $post ) {
    // Your code here.
    return $enabled;
}
add_filter( 'atmosphere_should_publish_bluesky_post', 'my_atmosphere_should_publish_bluesky_post_callback', 10, 2 );
```

## Parameters

- *`bool`* `$enabled` Whether to publish the Bluesky companion post. Default true.
- *`WP_Post`* `$post` The post being published.

## Files

- [includes/functions.php:1090](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/functions.php#L1090)
```php
\apply_filters( 'atmosphere_should_publish_bluesky_post', true, $post )
```



[← All Hooks](Hooks)
