
This filter is documented in wp-includes/class-wp-http-streams.php

## Auto-generated Example

```php
/**
 * This filter is documented in wp-includes/class-wp-http-streams.php.
 *
 * @param bool   $false 
 * @param string $url 
 * @return bool The filtered value.
 */
function my_https_local_ssl_verify_callback( bool $false, string $url ) {
    // Your code here.
    return $false;
}
add_filter( 'https_local_ssl_verify', 'my_https_local_ssl_verify_callback', 10, 2 );
```

## Parameters

- *`bool`* `$false`
- *`string`* `$url`

## Files

- [includes/wp-admin/class-health-check.php:381](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/wp-admin/class-health-check.php#L381)
```php
\apply_filters( 'https_local_ssl_verify', false, $url )
```



[← All Hooks](Hooks)
