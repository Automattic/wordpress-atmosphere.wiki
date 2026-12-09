
Filters whether Bluesky replies are imported as comments.

so it has the final say over the effective reply-import state.

## Auto-generated Example

```php
/**
 * Filters whether Bluesky replies are imported as comments.
 * 
 * so it has the final say over the effective reply-import state.
 *
 * @param bool $enabled 
 * @return bool The filtered value.
 */
function my_atmosphere_should_sync_replies_callback( bool $enabled ) {
    // Your code here.
    return $enabled;
}
add_filter( 'atmosphere_should_sync_replies', 'my_atmosphere_should_sync_replies_callback' );
```

## Parameters

- *`bool`* `$enabled` Whether reply import is effectively enabled.

## Files

- [includes/functions.php:1696](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/functions.php#L1696)
```php
\apply_filters( 'atmosphere_should_sync_replies', $enabled )
```



[← All Hooks](Hooks)
