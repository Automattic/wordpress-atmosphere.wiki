
Fires after an AT Protocol account is connected.

The OAuth callback has succeeded and the connection is persisted. Lets
a host plugin embedding ATmosphere purely as a connection layer react
— e.g. to invalidate its own caches or surface a confirmation.

## Auto-generated Example

```php
/**
 * Fires after an AT Protocol account is connected.
 * 
 * The OAuth callback has succeeded and the connection is persisted. Lets
 * a host plugin embedding ATmosphere purely as a connection layer react
 * — e.g. to invalidate its own caches or surface a confirmation.
 *
 * @param mixed $string 
 * @param mixed $string 
 */
function my_atmosphere_connected_callback( string, string ) {
    // Your code here.
}
add_action( 'atmosphere_connected', 'my_atmosphere_connected_callback', 10, 2 );
```

## Parameters

- `string` $did    The connected account's DID. Other variable names: `$resolved_did`
- `string` $handle The connected account's handle. Other variable names: `$resolved_handle`

## Files

- [includes/oauth/class-client.php:870](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/oauth/class-client.php#L870)
```php
\do_action( 'atmosphere_connected', (string) $resolved['did'], (string) $resolved['handle'] )
```



[← All Hooks](Hooks)
