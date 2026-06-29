
Filters the long-form composition strategy for this post.

## Auto-generated Example

```php
/**
 * Filters the long-form composition strategy for this post.
 *
 * @param string  $strategy 
 * @param WP_Post $post 
 * @return string The filtered value.
 */
function my_atmosphere_long_form_composition_callback( string $strategy, WP_Post $post ) {
    // Your code here.
    return $strategy;
}
add_filter( 'atmosphere_long_form_composition', 'my_atmosphere_long_form_composition_callback', 10, 2 );
```

## Parameters

- *`string`* `$strategy` Composition strategy key.
- *`WP_Post`* `$post` The post being transformed.

## Files

- [includes/transformer/class-post.php:340](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/transformer/class-post.php#L340)
```php
\apply_filters( 'atmosphere_long_form_composition', 'link-card', $this->object )
```

- [includes/transformer/class-post.php:1930](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/transformer/class-post.php#L1930)
```php
\apply_filters( 'atmosphere_long_form_composition', 'link-card', $this->object )
```



[← All Hooks](Hooks)
