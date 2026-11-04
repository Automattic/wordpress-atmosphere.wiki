
The default key covers the post ID and its stored content. Integrations
whose publishable-content output also depends on state the stored content
does not capture — an unsaved access-level override applied during a
preview projection, for instance — should append that state so each
variant gets its own cache slot instead of masking another's.

## Auto-generated Example

```php
/**
 * The default key covers the post ID and its stored content. Integrations
 * whose publishable-content output also depends on state the stored content
 * does not capture — an unsaved access-level override applied during a
 * preview projection, for instance — should append that state so each
 * variant gets its own cache slot instead of masking another's.
 *
 * @param string  $key 
 * @param WP_Post $post 
 * @return string The filtered value.
 */
function my_atmosphere_publishable_content_cache_key_callback( string $key, WP_Post $post ) {
    // Your code here.
    return $key;
}
add_filter( 'atmosphere_publishable_content_cache_key', 'my_atmosphere_publishable_content_cache_key_callback', 10, 2 );
```

## Parameters

- *`string`* `$key` The default cache key (post ID + content hash).
- *`WP_Post`* `$post` The post being published.

## Files

- [includes/functions.php:1363](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/functions.php#L1363)
```php
\apply_filters( 'atmosphere_publishable_content_cache_key', $key, $post )
```



[← All Hooks](Hooks)
