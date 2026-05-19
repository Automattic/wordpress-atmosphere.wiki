
Filters the content parser used for site.standard.document records.

Return a Content_Parser instance to provide a parser.
Return null to disable the content field entirely.

## Auto-generated Example

```php
/**
 * Filters the content parser used for site.standard.document records.
 * 
 * Return a Content_Parser instance to provide a parser.
 * Return null to disable the content field entirely.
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

- [includes/transformer/class-document.php:228](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/transformer/class-document.php#L228)
```php
\apply_filters( 'atmosphere_content_parser', null, $this->object )
```



[← All Hooks](Hooks)
