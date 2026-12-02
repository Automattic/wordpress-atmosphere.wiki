
Filters whether ATmosphere runs purely as a connection layer.

Return true when another plugin embeds ATmosphere solely to reuse its
AT Protocol connection. Automatic cross-posting, reaction import,
reply import, and comment publishing then default off, and Settings →
ATmosphere is hidden. The per-feature filters
have the final say, so individual behavioural lanes can still be re-enabled.

## Auto-generated Example

```php
/**
 * Filters whether ATmosphere runs purely as a connection layer.
 * 
 * Return true when another plugin embeds ATmosphere solely to reuse its
 * AT Protocol connection. Automatic cross-posting, reaction import,
 * reply import, and comment publishing then default off, and Settings →
 * ATmosphere is hidden. The per-feature filters
 * have the final say, so individual behavioural lanes can still be re-enabled.
 *
 * @param bool $connection_only 
 * @return bool The filtered value.
 */
function my_atmosphere_connection_only_mode_callback( bool $connection_only ) {
    // Your code here.
    return $connection_only;
}
add_filter( 'atmosphere_connection_only_mode', 'my_atmosphere_connection_only_mode_callback' );
```

## Parameters

- *`bool`* `$connection_only` Whether ATmosphere is embedded as a connection layer only. Default false.

## Files

- [includes/functions.php:1583](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/functions.php#L1583)
```php
\apply_filters( 'atmosphere_connection_only_mode', false )
```



[← All Hooks](Hooks)
