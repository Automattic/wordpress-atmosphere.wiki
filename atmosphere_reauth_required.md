
Fires when the connection first enters a reauth-required state.

A permanent OAuth failure (rejected/expired refresh token, a
changed encryption key, ...) has left the stored token unusable:
the account stays on file but publishing and sync short-circuit
until the user reconnects. Lets a host plugin surface its own
Fires once per transition, not on every repeated mark.

## Auto-generated Example

```php
/**
 * Fires when the connection first enters a reauth-required state.
 * 
 * A permanent OAuth failure (rejected/expired refresh token, a
 * changed encryption key, ...) has left the stored token unusable:
 * the account stays on file but publishing and sync short-circuit
 * until the user reconnects. Lets a host plugin surface its own
 * Fires once per transition, not on every repeated mark.
 *
 * @param mixed $string 
 * @param mixed $string_reason_machine-readable_reauth_reason_or_if_unspecified 
 */
function my_atmosphere_reauth_required_callback( string, $string_reason_machine-readable_reauth_reason_or_if_unspecified ) {
    // Your code here.
}
add_action( 'atmosphere_reauth_required', 'my_atmosphere_reauth_required_callback', 10, 2 );
```

## Parameters

- `string` $did    The affected account's DID, or '' if unknown. Other variable names: `$`
- `$string_reason_machine-readable_reauth_reason_or_if_unspecified` Other variable names: `$reason`

## Files

- [includes/oauth/class-client.php:1565](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/oauth/class-client.php#L1565)
```php
\do_action( 'atmosphere_reauth_required', (string) ( $current['did'] ?? '' ), $reason )
```



[← All Hooks](Hooks)
