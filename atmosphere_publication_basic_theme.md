
Filters the publication basicTheme object before record assembly.

Return a `site.standard.theme.basic`-shaped array to override
the derived value, or null to omit `basicTheme`.

## Auto-generated Example

```php
/**
 * Filters the publication basicTheme object before record assembly.
 * 
 * Return a `site.standard.theme.basic`-shaped array to override
 * the derived value, or null to omit `basicTheme`.
 *
 * @param array                $basic_theme 
 * @param array                $styles 
 * @param array<string,string> $palette 
 * @return array The filtered value.
 */
function my_atmosphere_publication_basic_theme_callback( array $basic_theme = null, array $styles, array<string,string> $palette ) {
    // Your code here.
    return null;
}
add_filter( 'atmosphere_publication_basic_theme', 'my_atmosphere_publication_basic_theme_callback', 10, 3 );
```

## Parameters

- *`array|null`* `$basic_theme` Current basicTheme object or null.
- *`array`* `$styles` Output of `wp_get_global_styles()`.
- *`array<string,string>`* `$palette` Slug => hex palette lookup.

## Files

- [includes/transformer/class-publication.php:307](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/transformer/class-publication.php#L307)
```php
\apply_filters( 'atmosphere_publication_basic_theme', $basic_theme, $styles, $palette )
```



[← All Hooks](Hooks)
