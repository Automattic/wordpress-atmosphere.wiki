## Auto-generated Example

```php
/**
 * Callback function for the 'atmosphere_reactions_max_items' filter.
 *
 * @param int $int 
 * @return int The filtered value.
 */
function my_atmosphere_reactions_max_items_callback( int $int ) {
    // Your code here.
    return $int;
}
add_filter( 'atmosphere_reactions_max_items', 'my_atmosphere_reactions_max_items_callback' );
```

## Parameters

- *`int`* `$int`

## Files

- [build/reactions/render.php:84](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/build/reactions/render.php#L84)
```php
apply_filters( 'atmosphere_reactions_max_items', 50 )
```

- [includes/rest/class-reactions-controller.php:99](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/rest/class-reactions-controller.php#L99)
```php
\apply_filters( 'atmosphere_reactions_max_items', 50 )
```

- [src/reactions/render.php:84](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/src/reactions/render.php#L84)
```php
apply_filters( 'atmosphere_reactions_max_items', 50 )
```



[← All Hooks](Hooks)
