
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
 */
function my_atmosphere_pre_render_publishable_content_callback( WP_Post $post ) {
    // Your code here.
}
add_action( 'atmosphere_pre_render_publishable_content', 'my_atmosphere_pre_render_publishable_content_callback' );
```

## Parameters

- *`WP_Post`* `$post` The post being rendered.

## Files

- [includes/functions.php:1471](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/functions.php#L1471)
```php
\do_action( 'atmosphere_pre_render_publishable_content', $post )
```



[← All Hooks](Hooks)
