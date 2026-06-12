
Filters the markdown produced from post content.

## Auto-generated Example

```php
/**
 * Filters the markdown produced from post content.
 *
 * @param string $markdown 
 * @param string $content 
 * @return string The filtered value.
 */
function my_atmosphere_html_to_markdown_callback( string $markdown, string $content ) {
    // Your code here.
    return $markdown;
}
add_filter( 'atmosphere_html_to_markdown', 'my_atmosphere_html_to_markdown_callback', 10, 2 );
```

## Parameters

- *`string`* `$markdown` Converted markdown.
- *`string`* `$content` Raw post content.

## Files

- [includes/content-parser/class-markpub.php:75](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/content-parser/class-markpub.php#L75)
```php
\apply_filters( 'atmosphere_html_to_markdown', $markdown, $content )
```



[← All Hooks](Hooks)
