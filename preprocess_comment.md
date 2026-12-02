## Auto-generated Example

```php
/**
 * Callback function for the 'preprocess_comment' filter.
 *
 * @param mixed $wp_slash 
 * @return mixed The filtered value.
 */
function my_preprocess_comment_callback( $wp_slash ) {
    // Your code here.
    return $wp_slash;
}
add_filter( 'preprocess_comment', 'my_preprocess_comment_callback' );
```

## Parameters

- `$wp_slash`

## Files

- [includes/class-reaction-sync.php:1718](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/class-reaction-sync.php#L1718)
```php
\apply_filters( 'preprocess_comment', \wp_slash( $comment_data ) )
```



[← All Hooks](Hooks)
