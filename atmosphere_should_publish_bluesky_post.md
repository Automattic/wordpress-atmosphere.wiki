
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
 * @param bool $enabled 
 * @return bool The filtered value.
 */
function my_atmosphere_should_publish_bluesky_post_callback( bool $enabled ) {
    // Your code here.
    return $enabled;
}
add_filter( 'atmosphere_should_publish_bluesky_post', 'my_atmosphere_should_publish_bluesky_post_callback' );
```

## Parameters

- *`bool`* `$enabled` Whether to publish the Bluesky companion post. Default true.

## Files

- [includes/functions.php:995](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/functions.php#L995)
```php
\apply_filters( 'atmosphere_should_publish_bluesky_post', true )
```



[← All Hooks](Hooks)
