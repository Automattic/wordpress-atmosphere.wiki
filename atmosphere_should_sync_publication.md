
Filters whether the site.standard.publication record is synced automatically.

running ATmosphere as a connection layer can re-enable publication upkeep.

## Auto-generated Example

```php
/**
 * Filters whether the site.standard.publication record is synced automatically.
 * 
 * running ATmosphere as a connection layer can re-enable publication upkeep.
 *
 * @param bool $enabled 
 * @return bool The filtered value.
 */
function my_atmosphere_should_sync_publication_callback( bool $enabled ) {
    // Your code here.
    return $enabled;
}
add_filter( 'atmosphere_should_sync_publication', 'my_atmosphere_should_sync_publication_callback' );
```

## Parameters

- *`bool`* `$enabled` Whether publication sync is effectively enabled.

## Files

- [includes/functions.php:1715](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/functions.php#L1715)
```php
\apply_filters( 'atmosphere_should_sync_publication', $enabled )
```



[← All Hooks](Hooks)
