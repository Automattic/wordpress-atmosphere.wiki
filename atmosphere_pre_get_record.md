
Short-circuits a getRecord read before the HTTP layer.

Mirrors `atmosphere_pre_apply_writes`: return an array (the getRecord
response) or a `WP_Error` to bypass the network; return null to run
the real request. Used by the Publisher test fixture.

## Auto-generated Example

```php
/**
 * Short-circuits a getRecord read before the HTTP layer.
 * 
 * Mirrors `atmosphere_pre_apply_writes`: return an array (the getRecord
 * response) or a `WP_Error` to bypass the network; return null to run
 * the real request. Used by the Publisher test fixture.
 *
 * @param array|\WP_Error $short_circuit 
 * @param string          $collection 
 * @param string          $rkey 
 * @return array|\WP_Error The filtered value.
 */
function my_atmosphere_pre_get_record_callback( array|\WP_Error $short_circuit = null, string $collection, string $rkey ) {
    // Your code here.
    return null;
}
add_filter( 'atmosphere_pre_get_record', 'my_atmosphere_pre_get_record_callback', 10, 3 );
```

## Parameters

- *`array|\WP_Error|null`* `$short_circuit` Canned response, or null to proceed.
- *`string`* `$collection` Collection NSID.
- *`string`* `$rkey` Record key.

## Files

- [includes/class-api.php:631](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/class-api.php#L631)
```php
\apply_filters( 'atmosphere_pre_get_record', null, $collection, $rkey )
```



[← All Hooks](Hooks)
