
Fires after the AT Protocol connection is torn down.

The local connection has been wiped (token revocation, if any, is
a host plugin drop its own connection-derived state without polling.

## Auto-generated Example

```php
/**
 * Fires after the AT Protocol connection is torn down.
 * 
 * The local connection has been wiped (token revocation, if any, is
 * a host plugin drop its own connection-derived state without polling.
 *
 * @param mixed $string 
 */
function my_atmosphere_disconnected_callback( string ) {
    // Your code here.
}
add_action( 'atmosphere_disconnected', 'my_atmosphere_disconnected_callback' );
```

## Parameters

- `string` $did The DID of the account that was disconnected, or '' if unknown. Other variable names: `$is_array`

## Files

- [includes/oauth/class-client.php:1655](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/oauth/class-client.php#L1655)
```php
\do_action( 'atmosphere_disconnected', \is_array( $conn ) ? (string) ( $conn['did'] ?? '' ) : '' )
```



[← All Hooks](Hooks)
