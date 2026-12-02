
Filters the OAuth redirect URI.

Allows consumers (e.g. wrapper plugins) to set their own callback
URL so the OAuth flow returns to their admin page instead of the
default Atmosphere settings page. The return MUST be a string
pointing at this site's admin area over HTTPS — anything else is
rejected to prevent a malicious or buggy filter from redirecting
OAuth codes off-site or over cleartext.

## Auto-generated Example

```php
/**
 * Filters the OAuth redirect URI.
 * 
 * Allows consumers (e.g. wrapper plugins) to set their own callback
 * URL so the OAuth flow returns to their admin page instead of the
 * default Atmosphere settings page. The return MUST be a string
 * pointing at this site's admin area over HTTPS — anything else is
 * rejected to prevent a malicious or buggy filter from redirecting
 * OAuth codes off-site or over cleartext.
 *
 * @param string $uri 
 * @return string The filtered value.
 */
function my_atmosphere_oauth_redirect_uri_callback( string $uri ) {
    // Your code here.
    return $uri;
}
add_filter( 'atmosphere_oauth_redirect_uri', 'my_atmosphere_oauth_redirect_uri_callback' );
```

## Parameters

- *`string`* `$uri` Default redirect URI.

## Files

- [includes/oauth/class-client.php:307](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/oauth/class-client.php#L307)
```php
\apply_filters( 'atmosphere_oauth_redirect_uri', $uri )
```



[← All Hooks](Hooks)
