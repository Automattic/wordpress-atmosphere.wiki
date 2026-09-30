
Filters whether Bluesky likes and reposts are imported as comments.

so it has the final say over the effective reaction-import state.

## Auto-generated Example

```php
/**
 * Filters whether Bluesky likes and reposts are imported as comments.
 * 
 * so it has the final say over the effective reaction-import state.
 *
 * @param bool $enabled 
 * @return bool The filtered value.
 */
function my_atmosphere_should_sync_reactions_callback( bool $enabled ) {
    // Your code here.
    return $enabled;
}
add_filter( 'atmosphere_should_sync_reactions', 'my_atmosphere_should_sync_reactions_callback' );
```

## Parameters

- *`bool`* `$enabled` Whether reaction import is effectively enabled.

## Files

- [includes/functions.php:1592](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/functions.php#L1592)
```php
\apply_filters( 'atmosphere_should_sync_reactions', $enabled )
```



[← All Hooks](Hooks)
