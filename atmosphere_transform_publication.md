
Filters the site.standard.publication record.

Filters that return a non-array fall back to the pre-filter
record.

## Auto-generated Example

```php
/**
 * Filters the site.standard.publication record.
 * 
 * Filters that return a non-array fall back to the pre-filter
 * record.
 *
 * @param array $record 
 * @return array The filtered value.
 */
function my_atmosphere_transform_publication_callback( array $record ) {
    // Your code here.
    return $record;
}
add_filter( 'atmosphere_transform_publication', 'my_atmosphere_transform_publication_callback' );
```

## Parameters

- *`array`* `$record` Publication record.

## Files

- [includes/transformer/class-publication.php:183](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/transformer/class-publication.php#L183)
```php
\apply_filters( 'atmosphere_transform_publication', $record )
```



[← All Hooks](Hooks)
