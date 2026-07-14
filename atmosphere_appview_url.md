
Filters the fully assembled AT Protocol appview web URL.

Use this to rewrite the entire URL — including the route, e.g.
'/account/<did>' instead of '/profile/<did>', or a custom hashtag
route — by rebuilding it from the parts in $context. Return a complete
URL; it is escaped by the caller, not here.

## Auto-generated Example

```php
/**
 * Filters the fully assembled AT Protocol appview web URL.
 * 
 * Use this to rewrite the entire URL — including the route, e.g.
 * '/account/<did>' instead of '/profile/<did>', or a custom hashtag
 * route — by rebuilding it from the parts in $context. Return a complete
 * URL; it is escaped by the caller, not here.
 *
 * @param string $string 
 * @param mixed $string 
 * @param array  $context 
 * @return string The filtered value.
 */
function my_atmosphere_appview_url_callback( string string, string, array $context ) {
    // Your code here.
    return string;
}
add_filter( 'atmosphere_appview_url', 'my_atmosphere_appview_url_callback', 10, 3 );
```

## Parameters

- *`string`* `string` $url     Assembled URL, e.g. 'https://bsky.app/profile/<did>'. Other variable names: `$url`
- `string` $path    Path that was appended, e.g. 'profile/<did>'. Other variable names: `$path`
- *`array`* `$context` Available parts: type, did, handle, rkey, tag.

## Files

- [includes/functions.php:101](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/functions.php#L101)
```php
\apply_filters( 'atmosphere_appview_url', $url, $path, $context )
```



[← All Hooks](Hooks)
