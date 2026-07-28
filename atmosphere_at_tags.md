
Filters the AT Tags emitted in the page head.

Keyed by tag name, each holding a list of AT-URIs; a name with
an empty list prints nothing. This is the supported way to add
the tags the plugin does not emit itself — `at:me`, `at:author`,
or a namespaced `at:{namespace}:{property}` property. Neither
identity tag ships by default: a site has exactly one connected
account, so `at:author` would attribute every post on a
multi-author site to whoever connected it.

## Auto-generated Example

```php
/**
 * Filters the AT Tags emitted in the page head.
 * 
 * Keyed by tag name, each holding a list of AT-URIs; a name with
 * an empty list prints nothing. This is the supported way to add
 * the tags the plugin does not emit itself — `at:me`, `at:author`,
 * or a namespaced `at:{namespace}:{property}` property. Neither
 * identity tag ships by default: a site has exactly one connected
 * account, so `at:author` would attribute every post on a
 * multi-author site to whoever connected it.
 *
 * @param array<string, $string[]> 
 * @return array<string, The filtered value.
 */
function my_atmosphere_at_tags_callback( array<string, string[]> ) {
    // Your code here.
    return string[]>;
}
add_filter( 'atmosphere_at_tags', 'my_atmosphere_at_tags_callback' );
```

## Parameters

- *`array<string,`* `string[]>` $tags Tag name => list of AT-URIs.

## Files

- [includes/class-atmosphere.php:836](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/class-atmosphere.php#L836)
```php
\apply_filters( 'atmosphere_at_tags', $tags )
```



[← All Hooks](Hooks)
