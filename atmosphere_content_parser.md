
Filters the content parser used for site.standard.document records.

## Auto-generated Example

```php
/**
 * Filters the content parser used for site.standard.document records.
 *
 * @param Atmosphere\Content_Parser $parser 
 * @param WP_Post                   $post 
 * @return Atmosphere\Content_Parser The filtered value.
 */
function my_atmosphere_content_parser_callback( Atmosphere\Content_Parser $parser = null, WP_Post $post ) {
    // Your code here.
    return null;
}
add_filter( 'atmosphere_content_parser', 'my_atmosphere_content_parser_callback', 10, 2 );
```

## Parameters

- *`Atmosphere\Content_Parser|null`* `$parser` The content parser. Default: null.
- *`WP_Post`* `$post` The WordPress post.

## Files

- [includes/transformer/class-document.php:420](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/transformer/class-document.php#L420)
```php
\apply_filters( 'atmosphere_content_parser', null, $this->object )
```



[← All Hooks](Hooks)
