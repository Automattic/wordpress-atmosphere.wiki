
Fires after a post publish attempt completes, with the final result.

Subscribers can use this to react to success or failure — for
example, to instrument metrics, surface notifications, or schedule
follow-up jobs. Fires exactly once per `publish_post()` invocation
regardless of which internal path produced the result.

## Auto-generated Example

```php
/**
 * Fires after a post publish attempt completes, with the final result.
 * 
 * Subscribers can use this to react to success or failure — for
 * example, to instrument metrics, surface notifications, or schedule
 * follow-up jobs. Fires exactly once per `publish_post()` invocation
 * regardless of which internal path produced the result.
 *
 * @param WP_Post         $post 
 * @param array|\WP_Error $result 
 */
function my_atmosphere_publish_post_result_callback( WP_Post $post, array|\WP_Error $result ) {
    // Your code here.
}
add_action( 'atmosphere_publish_post_result', 'my_atmosphere_publish_post_result_callback', 10, 2 );
```

## Parameters

- *`WP_Post`* `$post` The post that was published.
- *`array|\WP_Error`* `$result` `applyWrites` response on success, `WP_Error` on failure.

## Files

- [includes/class-publisher.php:104](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/class-publisher.php#L104)
```php
\do_action( 'atmosphere_publish_post_result', $post, $result )
```

- [includes/class-publisher.php:122](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/class-publisher.php#L122)
```php
\do_action( 'atmosphere_publish_post_result', $post, $result )
```

- [includes/class-publisher.php:186](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/class-publisher.php#L186)
```php
\do_action( 'atmosphere_publish_post_result', $post, $result )
```



[← All Hooks](Hooks)
