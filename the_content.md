## Auto-generated Example

```php
/**
 * Callback function for the 'the_content' filter.
 *
 * @param mixed $post_content 
 * @return mixed The filtered value.
 */
function my_the_content_callback( $post_content ) {
    // Your code here.
    return $post_content;
}
add_filter( 'the_content', 'my_the_content_callback' );
```

## Parameters

- `$post_content` Other variable names: `$object->post_content`

## Files

- [includes/transformer/class-base.php:301](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/transformer/class-base.php#L301)
```php
\apply_filters( 'the_content', $post->post_content )
```

- [includes/transformer/class-post.php:2056](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/transformer/class-post.php#L2056)
```php
\apply_filters( 'the_content', $this->object->post_content )
```

- [includes/content-parser/class-parser-base.php:143](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/content-parser/class-parser-base.php#L143)
```php
\apply_filters( 'the_content', $post->post_content )
```



[← All Hooks](Hooks)
