
Filters the `the_content` callbacks treated as the paywall.

Only these exact string callbacks are stepped aside during a
publishable render. The list is deliberately narrow: bypassing an
unknown third-party paywall for the post under render could leak a
body ATmosphere did not narrow, whereas an unmatched paywall merely
replaces the already-narrowed body with its subscribe form. A host
whose paywall lives under another name can append it — after also
narrowing its gated content via `atmosphere_publishable_content`.

## Auto-generated Example

```php
/**
 * Filters the `the_content` callbacks treated as the paywall.
 * 
 * Only these exact string callbacks are stepped aside during a
 * publishable render. The list is deliberately narrow: bypassing an
 * unknown third-party paywall for the post under render could leak a
 * body ATmosphere did not narrow, whereas an unmatched paywall merely
 * replaces the already-narrowed body with its subscribe form. A host
 * whose paywall lives under another name can append it — after also
 * narrowing its gated content via `atmosphere_publishable_content`.
 *
 * @param Atmosphere\string[] $callbacks 
 * @return Atmosphere\string[] The filtered value.
 */
function my_atmosphere_paywall_content_filters_callback( Atmosphere\string[] $callbacks ) {
    // Your code here.
    return $callbacks;
}
add_filter( 'atmosphere_paywall_content_filters', 'my_atmosphere_paywall_content_filters_callback' );
```

## Parameters

- *`Atmosphere\string[]`* `$callbacks` Callback names to suspend.

## Files

- [integrations/class-jetpack.php:341](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/integrations/class-jetpack.php#L341)
```php
\apply_filters( 'atmosphere_paywall_content_filters', array( self::PAYWALL_CONTENT_FILTER ) )
```



[← All Hooks](Hooks)
