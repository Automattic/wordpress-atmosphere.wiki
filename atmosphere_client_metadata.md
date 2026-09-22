
Filters the OAuth client metadata served at the REST endpoint.

Filters MUST return an array containing:

- `client_id`: non-empty string. It is validated, but the served
document always carries this controller's own `client_id`,
`token_endpoint_auth_method` and, for the confidential client,
`token_endpoint_auth_signing_alg` and `jwks`: those fields are
reset after the filter runs, and any `jwks_uri` is dropped. A
filter can shape the display fields, scopes and redirect URIs.
- `redirect_uris`: non-empty list of non-empty strings, where
every entry is rooted at this site's admin over HTTPS
(`admin_url('', 'https')` prefix). Off-site / empty /
non-string / HTTP-scheme / nested-array entries cause the
entire filter result to be rejected.

Anything else falls back to the unfiltered metadata. The
metadata endpoint is public, so an attacker-supplied
`redirect_uris` entry would let them drive this site's
`client_id` with their own redirect target. Gate
entries individually, matching the validation
the inbound `atmosphere_oauth_redirect_uri` filter.


client, `v1` for the public client of legacy sessions.

## Auto-generated Example

```php
/**
 * Filters the OAuth client metadata served at the REST endpoint.
 * 
 * Filters MUST return an array containing:
 * 
 * - `client_id`: non-empty string. It is validated, but the served
 * document always carries this controller's own `client_id`,
 * `token_endpoint_auth_method` and, for the confidential client,
 * `token_endpoint_auth_signing_alg` and `jwks`: those fields are
 * reset after the filter runs, and any `jwks_uri` is dropped. A
 * filter can shape the display fields, scopes and redirect URIs.
 * - `redirect_uris`: non-empty list of non-empty strings, where
 * every entry is rooted at this site's admin over HTTPS
 * (`admin_url('', 'https')` prefix). Off-site / empty /
 * non-string / HTTP-scheme / nested-array entries cause the
 * entire filter result to be rejected.
 * 
 * Anything else falls back to the unfiltered metadata. The
 * metadata endpoint is public, so an attacker-supplied
 * `redirect_uris` entry would let them drive this site's
 * `client_id` with their own redirect target. Gate
 * entries individually, matching the validation
 * the inbound `atmosphere_oauth_redirect_uri` filter.
 * 
 * 
 * client, `v1` for the public client of legacy sessions.
 *
 * @param array  $metadata 
 * @param string $version 
 * @return array The filtered value.
 */
function my_atmosphere_client_metadata_callback( array $metadata, string $version ) {
    // Your code here.
    return $metadata;
}
add_filter( 'atmosphere_client_metadata', 'my_atmosphere_client_metadata_callback', 10, 2 );
```

## Parameters

- *`array`* `$metadata` Client metadata.
- *`string`* `$version` Document version: `v2` for the confidential

## Files

- [includes/rest/class-client-metadata-controller.php:191](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/rest/class-client-metadata-controller.php#L191)
```php
\apply_filters( 'atmosphere_client_metadata', $metadata, static::VERSION )
```



[← All Hooks](Hooks)
