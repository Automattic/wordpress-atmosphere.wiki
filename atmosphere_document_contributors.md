
Filters the site.standard.document contributor list.

Return an array of contributor objects. Each contributor must
include a DID; optional role and displayName values are
sanitized and capped to the lexicon's 100-grapheme limit.
Return null or an empty array to omit the field.

## Auto-generated Example

```php
/**
 * Filters the site.standard.document contributor list.
 * 
 * Return an array of contributor objects. Each contributor must
 * include a DID; optional role and displayName values are
 * sanitized and capped to the lexicon's 100-grapheme limit.
 * Return null or an empty array to omit the field.
 *
 * @param array   $contributors 
 * @param WP_Post $post 
 * @return array The filtered value.
 */
function my_atmosphere_document_contributors_callback( array $contributors = null, WP_Post $post ) {
    // Your code here.
    return null;
}
add_filter( 'atmosphere_document_contributors', 'my_atmosphere_document_contributors_callback', 10, 2 );
```

## Parameters

- *`array|null`* `$contributors` Contributor list, or null to omit.
- *`WP_Post`* `$post` WordPress post.

## Files

- [includes/transformer/class-document.php:217](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/transformer/class-document.php#L217)
```php
\apply_filters( 'atmosphere_document_contributors', null, $this->object )
```



[← All Hooks](Hooks)
