
Filters the short link for a post.

Runs last, so a site already running its own shortener (Hum, or
anything else claiming `rel=shortlink`) can take the field back
without unhooking anything. Return an empty string to fall
through to WordPress's own `?p=` short link.

## Auto-generated Example

```php
/**
 * Filters the short link for a post.
 * 
 * Runs last, so a site already running its own shortener (Hum, or
 * anything else claiming `rel=shortlink`) can take the field back
 * without unhooking anything. Return an empty string to fall
 * through to WordPress's own `?p=` short link.
 *
 * @param string $url 
 * @param int    $post_id 
 * @param string $tid 
 * @return string The filtered value.
 */
function my_atmosphere_link_callback( string $url, int $post_id, string $tid ) {
    // Your code here.
    return $url;
}
add_filter( 'atmosphere_link', 'my_atmosphere_link_callback', 10, 3 );
```

## Parameters

- *`string`* `$url` The rkey short link.
- *`int`* `$post_id` Post the link points at.
- *`string`* `$tid` The rkey the link is built from.

## Files

- [includes/class-link.php:200](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/class-link.php#L200)
```php
\apply_filters( 'atmosphere_link', $url, $post_id, $tid )
```



[← All Hooks](Hooks)
