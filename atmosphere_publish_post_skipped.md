
Fires when a post that would have been shared to Bluesky is skipped.

`atmosphere_publish_post_result` only fires once a publish job
runs. This covers the case where none was queued, so a site can
send its own alert for both.

## Auto-generated Example

```php
/**
 * Fires when a post that would have been shared to Bluesky is skipped.
 * 
 * `atmosphere_publish_post_result` only fires once a publish job
 * runs. This covers the case where none was queued, so a site can
 * send its own alert for both.
 *
 * @param WP_Post  $post 
 * @param WP_Error $reason 
 */
function my_atmosphere_publish_post_skipped_callback( WP_Post $post, WP_Error $reason ) {
    // Your code here.
}
add_action( 'atmosphere_publish_post_skipped', 'my_atmosphere_publish_post_skipped_callback', 10, 2 );
```

## Parameters

- *`WP_Post`* `$post` The post that was not shared.
- *`WP_Error`* `$reason` Why it was skipped.

## Files

- [includes/class-atmosphere.php:2689](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/class-atmosphere.php#L2689)
```php
\do_action( 'atmosphere_publish_post_skipped', $post, $reason )
```



[← All Hooks](Hooks)
