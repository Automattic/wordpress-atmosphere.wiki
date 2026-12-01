
Filters the comment types that may be published to Bluesky.

Only ordinary comments by default. Other types can be private,
like editor notes (`note`) or WooCommerce order notes, or are
not written by the commenter, like trackbacks and pingbacks.

## Auto-generated Example

```php
/**
 * Filters the comment types that may be published to Bluesky.
 * 
 * Only ordinary comments by default. Other types can be private,
 * like editor notes (`note`) or WooCommerce order notes, or are
 * not written by the commenter, like trackbacks and pingbacks.
 *
 * @param array $string[] 
 * @return array The filtered value.
 */
function my_atmosphere_publishable_comment_types_callback( array string[] ) {
    // Your code here.
    return string[];
}
add_filter( 'atmosphere_publishable_comment_types', 'my_atmosphere_publishable_comment_types_callback' );
```

## Parameters

- *`array`* `string[]` $types Publishable comment types. `''` is a comment saved before WordPress 5.5. Other variable names: `$string_list`

## Files

- [includes/class-atmosphere.php:1858](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/class-atmosphere.php#L1858)
```php
\apply_filters( 'atmosphere_publishable_comment_types', array( '', 'comment' ) )
```



[← All Hooks](Hooks)
