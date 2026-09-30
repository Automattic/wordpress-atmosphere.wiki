
Filters where every reconnect prompt sends the reader.

Runs last, so a host plugin driving the connection itself can point
the admin notice, both editor surfaces, and Site Health at its own
screen. Returning '' drops the link and leaves the prompts as plain
text, which is what happens by default when there is no screen to
link to.

## Auto-generated Example

```php
/**
 * Filters where every reconnect prompt sends the reader.
 * 
 * Runs last, so a host plugin driving the connection itself can point
 * the admin notice, both editor surfaces, and Site Health at its own
 * screen. Returning '' drops the link and leaves the prompts as plain
 * text, which is what happens by default when there is no screen to
 * link to.
 *
 * @param string $string 
 * @return string The filtered value.
 */
function my_atmosphere_reconnect_url_callback( string string ) {
    // Your code here.
    return string;
}
add_filter( 'atmosphere_reconnect_url', 'my_atmosphere_reconnect_url_callback' );
```

## Parameters

- *`string`* `string` $url Admin URL to reconnect at, or '' when there is none. Other variable names: `$url`

## Files

- [includes/functions.php:1033](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/functions.php#L1033)
```php
\apply_filters( 'atmosphere_reconnect_url', $url )
```



[← All Hooks](Hooks)
