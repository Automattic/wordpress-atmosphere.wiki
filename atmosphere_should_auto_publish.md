
Filters whether posts are automatically cross-posted to Bluesky on publish.

so it is the final authority: a host that keeps ATmosphere in
connection-only mode but still wants automatic cross-posting can return
true here.

## Auto-generated Example

```php
/**
 * Filters whether posts are automatically cross-posted to Bluesky on publish.
 * 
 * so it is the final authority: a host that keeps ATmosphere in
 * connection-only mode but still wants automatic cross-posting can return
 * true here.
 *
 * @param bool $enabled 
 * @return bool The filtered value.
 */
function my_atmosphere_should_auto_publish_callback( bool $enabled ) {
    // Your code here.
    return $enabled;
}
add_filter( 'atmosphere_should_auto_publish', 'my_atmosphere_should_auto_publish_callback' );
```

## Parameters

- *`bool`* `$enabled` Whether auto-publish is effectively enabled.

## Files

- [includes/functions.php:1520](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/functions.php#L1520)
```php
\apply_filters( 'atmosphere_should_auto_publish', $enabled )
```



[← All Hooks](Hooks)
