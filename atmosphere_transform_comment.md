
Filters the app.bsky.feed.post comment reply record before publishing.

Filters that return a non-array fall back to the pre-filter
record.

## Auto-generated Example

```php
/**
 * Filters the app.bsky.feed.post comment reply record before publishing.
 * 
 * Filters that return a non-array fall back to the pre-filter
 * record.
 *
 * @param array      $record 
 * @param WP_Comment $comment 
 * @return array The filtered value.
 */
function my_atmosphere_transform_comment_callback( array $record, WP_Comment $comment ) {
    // Your code here.
    return $record;
}
add_filter( 'atmosphere_transform_comment', 'my_atmosphere_transform_comment_callback', 10, 2 );
```

## Parameters

- *`array`* `$record` Bsky post record.
- *`WP_Comment`* `$comment` WordPress comment.

## Files

- [includes/transformer/class-comment.php:114](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/transformer/class-comment.php#L114)
```php
\apply_filters( 'atmosphere_transform_comment', $record, $comment )
```



[← All Hooks](Hooks)
