
Fires before ATmosphere renders a post's publishable content.

Membership integrations suspend their own `the_content` gating here so it
does not overwrite the already-narrowed body. Must be mirrored by

## Auto-generated Example

```php
/**
 * Fires before ATmosphere renders a post's publishable content.
 * 
 * Membership integrations suspend their own `the_content` gating here so it
 * does not overwrite the already-narrowed body. Must be mirrored by.
 *
 * @param WP_Post $post 
 * @return WP_Post The filtered value.
 */
function my_the_content_callback( WP_Post $post ) {
    // Your code here.
    return $post;
}
add_filter( 'the_content', 'my_the_content_callback' );
```

## Parameters

- *`WP_Post`* `$post` The post being rendered.

## Files

- [includes/functions.php:1404](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/functions.php#L1404)
```php
\apply_filters( 'the_content', $content )
```



[← All Hooks](Hooks)
