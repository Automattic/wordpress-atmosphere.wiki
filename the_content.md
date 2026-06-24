## Auto-generated Example

```php
/**
 * Callback function for the 'the_content' filter.
 *
 * @param mixed $object->post_content 
 * @return mixed The filtered value.
 */
function my_the_content_callback( $object->post_content ) {
    // Your code here.
    return $object->post_content;
}
add_filter( 'the_content', 'my_the_content_callback' );
```

## Parameters

- `$object->post_content` Other variable names: `$post_content`

## Files

- [includes/transformer/class-post.php:1556](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/transformer/class-post.php#L1556)
```php
\apply_filters( 'the_content', $this->object->post_content )
```

- [includes/transformer/class-base.php:199](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/transformer/class-base.php#L199)
```php
\apply_filters( 'the_content', $post->post_content )
```

- [includes/content-parser/class-parser-base.php:143](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/content-parser/class-parser-base.php#L143)
```php
\apply_filters( 'the_content', $post->post_content )
```



[← All Hooks](Hooks)
