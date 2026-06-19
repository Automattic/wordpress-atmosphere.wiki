
Filters whether a comment should be published to Bluesky.

## Auto-generated Example

```php
/**
 * Filters whether a comment should be published to Bluesky.
 *
 * @param bool       $should 
 * @param WP_Comment $comment 
 * @return bool The filtered value.
 */
function my_atmosphere_should_publish_comment_callback( bool $should, WP_Comment $comment ) {
    // Your code here.
    return $should;
}
add_filter( 'atmosphere_should_publish_comment', 'my_atmosphere_should_publish_comment_callback', 10, 2 );
```

## Parameters

- *`bool`* `$should` Whether to publish.
- *`WP_Comment`* `$comment` Comment object.

## Files

- [includes/class-atmosphere.php:1130](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/class-atmosphere.php#L1130)
```php
\apply_filters( 'atmosphere_should_publish_comment', $should, $comment )
```



[← All Hooks](Hooks)
