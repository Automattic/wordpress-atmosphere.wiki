## Auto-generated Example

```php
/**
 * Callback function for the 'atmosphere_pre_projection' action.
 *
 * @param mixed $draft 
 * @param mixed $request 
 */
function my_atmosphere_pre_projection_callback( $draft, $request ) {
    // Your code here.
}
add_action( 'atmosphere_pre_projection', 'my_atmosphere_pre_projection_callback', 10, 2 );
```

## Parameters

- `$draft`
- `$request`

## Files

- [includes/rest/admin/class-pre-publish-controller.php:290](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/rest/admin/class-pre-publish-controller.php#L290)
```php
\do_action( 'atmosphere_pre_projection', $draft, $request )
```



[← All Hooks](Hooks)
