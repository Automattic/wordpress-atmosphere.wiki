
Filters whether the record-id link is advertised as `rel=shortlink`.

Runs last, so it overrides the stored setting either way.

## Auto-generated Example

```php
/**
 * Filters whether the record-id link is advertised as `rel=shortlink`.
 * 
 * Runs last, so it overrides the stored setting either way.
 *
 * @param bool $enabled 
 * @return bool The filtered value.
 */
function my_atmosphere_should_advertise_shortlink_callback( bool $enabled ) {
    // Your code here.
    return $enabled;
}
add_filter( 'atmosphere_should_advertise_shortlink', 'my_atmosphere_should_advertise_shortlink_callback' );
```

## Parameters

- *`bool`* `$enabled` Whether the link is advertised as the short link.

## Files

- [includes/functions.php:708](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/functions.php#L708)
```php
\apply_filters( 'atmosphere_should_advertise_shortlink', $enabled )
```



[← All Hooks](Hooks)
