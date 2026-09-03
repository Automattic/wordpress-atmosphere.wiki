## Auto-generated Example

```php
/**
 * Callback function for the 'atmosphere_post_projection' action.
 *
 * @param mixed $draft 
 * @param mixed $request 
 */
function my_atmosphere_post_projection_callback( $draft, $request ) {
    // Your code here.
}
add_action( 'atmosphere_post_projection', 'my_atmosphere_post_projection_callback', 10, 2 );
```

## Parameters

- `$draft`
- `$request`

## Files

- [includes/rest/admin/class-pre-publish-controller.php:294](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/rest/admin/class-pre-publish-controller.php#L294)
```php
\do_action( 'atmosphere_post_projection', $draft, $request )
```



[← All Hooks](Hooks)
