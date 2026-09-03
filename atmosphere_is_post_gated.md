
Filters whether a post counts as gated.

The default detects narrowing by comparing the publishable content
against the stored `post_content` byte for byte. Integrations should
correct both error directions: return true for gating the comparison
cannot see (a whole-post access level on an empty or image-only body),
and false when a re-serializing parser changed the markup without
actually gating anything.

## Auto-generated Example

```php
/**
 * Filters whether a post counts as gated.
 * 
 * The default detects narrowing by comparing the publishable content
 * against the stored `post_content` byte for byte. Integrations should
 * correct both error directions: return true for gating the comparison
 * cannot see (a whole-post access level on an empty or image-only body),
 * and false when a re-serializing parser changed the markup without
 * actually gating anything.
 *
 * @param bool    $gated 
 * @param WP_Post $post 
 * @return bool The filtered value.
 */
function my_atmosphere_is_post_gated_callback( bool $gated, WP_Post $post ) {
    // Your code here.
    return $gated;
}
add_filter( 'atmosphere_is_post_gated', 'my_atmosphere_is_post_gated_callback', 10, 2 );
```

## Parameters

- *`bool`* `$gated` Whether the post is gated.
- *`WP_Post`* `$post` The post being checked.

## Files

- [includes/functions.php:1317](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/functions.php#L1317)
```php
\apply_filters( 'atmosphere_is_post_gated', $gated, $post )
```



[← All Hooks](Hooks)
