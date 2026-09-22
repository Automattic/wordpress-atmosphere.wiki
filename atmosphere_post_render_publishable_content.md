
Fires after ATmosphere renders a post's publishable content.

## Auto-generated Example

```php
/**
 * Fires after ATmosphere renders a post's publishable content.
 *
 * @param WP_Post $post 
 */
function my_atmosphere_post_render_publishable_content_callback( WP_Post $post ) {
    // Your code here.
}
add_action( 'atmosphere_post_render_publishable_content', 'my_atmosphere_post_render_publishable_content_callback' );
```

## Parameters

- *`WP_Post`* `$post` The post that was rendered.

## Files

- [includes/functions.php:1434](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/functions.php#L1434)
```php
\do_action( 'atmosphere_post_render_publishable_content', $post )
```



[← All Hooks](Hooks)
