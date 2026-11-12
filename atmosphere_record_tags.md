
Filters the tag list for a post's AT Protocol records.

Runs before the 8-tag cap and before any record is built, so
the `app.bsky.feed.post` and the `site.standard.document` for
a post always see the same list. Use it to drop junk terms a
migration left behind, or to feed the records from a taxonomy
the plugin does not read.

This is the filter to reach for rather than
`atmosphere_transform_document` / `atmosphere_transform_bsky_post`:
those run after the cap, so dropping a tag there shortens the
list instead of making room for the next one.

Names arrive as WordPress stores them, entity-encoded
(`Rock &amp; Roll`). The return value is normalized before
use. Entries that are not strings are dropped, the rest are
entity-decoded and trimmed, empties are removed, and the
result is de-duplicated and capped again at
carries, not how long each one is: both lexicons also bound a
single tag (64 graphemes for `app.bsky.feed.post`), and an
over-long entry is passed through as-is, exactly as an
over-long WordPress tag name already is. A filter that builds
tag names rather than picking from existing terms should keep
them short itself.

## Auto-generated Example

```php
/**
 * Filters the tag list for a post's AT Protocol records.
 * 
 * Runs before the 8-tag cap and before any record is built, so
 * the `app.bsky.feed.post` and the `site.standard.document` for
 * a post always see the same list. Use it to drop junk terms a
 * migration left behind, or to feed the records from a taxonomy
 * the plugin does not read.
 * 
 * This is the filter to reach for rather than
 * `atmosphere_transform_document` / `atmosphere_transform_bsky_post`:
 * those run after the cap, so dropping a tag there shortens the
 * list instead of making room for the next one.
 * 
 * Names arrive as WordPress stores them, entity-encoded
 * (`Rock &amp; Roll`). The return value is normalized before
 * use. Entries that are not strings are dropped, the rest are
 * entity-decoded and trimmed, empties are removed, and the
 * result is de-duplicated and capped again at
 * carries, not how long each one is: both lexicons also bound a
 * single tag (64 graphemes for `app.bsky.feed.post`), and an
 * over-long entry is passed through as-is, exactly as an
 * over-long WordPress tag name already is. A filter that builds
 * tag names rather than picking from existing terms should keep
 * them short itself.
 *
 * @param mixed $string[] 
 * @param WP_Post $post 
 * @return mixed The filtered value.
 */
function my_atmosphere_record_tags_callback( string[], WP_Post $post ) {
    // Your code here.
    return string[];
}
add_filter( 'atmosphere_record_tags', 'my_atmosphere_record_tags_callback', 10, 2 );
```

## Parameters

- `string[]` $tags Tag names collected from the post's tags and categories. Other variable names: `$tags`
- *`WP_Post`* `$post` WordPress post.

## Files

- [includes/transformer/class-base.php:327](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/transformer/class-base.php#L327)
```php
\apply_filters( 'atmosphere_record_tags', $tags, $post )
```



[← All Hooks](Hooks)
