
Filters the site.standard.document record before publishing.

Filters that return a non-array fall back to the pre-filter
record.

## Auto-generated Example

```php
/**
 * Filters the site.standard.document record before publishing.
 * 
 * Filters that return a non-array fall back to the pre-filter
 * record.
 *
 * @param array   $record 
 * @param WP_Post $post 
 * @return array The filtered value.
 */
function my_atmosphere_transform_document_callback( array $record, WP_Post $post ) {
    // Your code here.
    return $record;
}
add_filter( 'atmosphere_transform_document', 'my_atmosphere_transform_document_callback', 10, 2 );
```

## Parameters

- *`array`* `$record` Document record.
- *`WP_Post`* `$post` WordPress post.

## Files

- [includes/transformer/class-document.php:161](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/transformer/class-document.php#L161)
```php
\apply_filters( 'atmosphere_transform_document', $record, $this->object )
```



[← All Hooks](Hooks)
