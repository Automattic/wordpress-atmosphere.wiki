
Filters the handle typeahead endpoint used across the plugin's admin UI.


typeahead and require manual handle entry.

## Auto-generated Example

```php
/**
 * Filters the handle typeahead endpoint used across the plugin's admin UI.
 * 
 * 
 * typeahead and require manual handle entry.
 *
 * @param string $string 
 * @return string The filtered value.
 */
function my_atmosphere_handle_typeahead_url_callback( string string ) {
    // Your code here.
    return string;
}
add_filter( 'atmosphere_handle_typeahead_url', 'my_atmosphere_handle_typeahead_url_callback' );
```

## Parameters

- *`string`* `string` $url Default typeahead XRPC endpoint. Return '' to disable Other variable names: `$https___public_api_bsky_app_xrpc_app_bsky_actor_searchactorstypeahead`

## Files

- [includes/functions.php:184](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/functions.php#L184)
```php
\apply_filters(
		'atmosphere_handle_typeahead_url',
		'https://public.api.bsky.app/xrpc/app.bsky.actor.searchActorsTypeahead'
	)
```



[← All Hooks](Hooks)
