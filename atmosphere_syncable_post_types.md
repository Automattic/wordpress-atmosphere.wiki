
Filters the post types that support ATmosphere publishing.

Runs after the option and native `add_post_type_support()`
opt-ins are merged, so plugins can add or remove either source.

## Auto-generated Example

```php
/**
 * Filters the post types that support ATmosphere publishing.
 * 
 * Runs after the option and native `add_post_type_support()`
 * opt-ins are merged, so plugins can add or remove either source.
 *
 * @param Atmosphere\string[] $post_types 
 * @return Atmosphere\string[] The filtered value.
 */
function my_atmosphere_syncable_post_types_callback( Atmosphere\string[] $post_types ) {
    // Your code here.
    return $post_types;
}
add_filter( 'atmosphere_syncable_post_types', 'my_atmosphere_syncable_post_types_callback' );
```

## Parameters

- *`Atmosphere\string[]`* `$post_types` Post type slugs.

## Files

- [includes/class-post-types.php:39](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/class-post-types.php#L39)
```php
\apply_filters( 'atmosphere_syncable_post_types', $post_types )
```



[← All Hooks](Hooks)
