
Filters the portion of a post's content that is safe to federate.

Membership/paywall integrations hook this to strip gated content in a
visitor-independent way. Return only the publicly readable portion of
`$content`; return `''` when the whole post is gated. Callbacks must not
depend on the current user, cookies, or session state, and must fail
closed (return less on any ambiguity). When nothing is gated, return the
content byte-for-byte unchanged: consumers detect narrowing by comparing
an unnecessary serialize round-trip reads as gating.

## Auto-generated Example

```php
/**
 * Filters the portion of a post's content that is safe to federate.
 * 
 * Membership/paywall integrations hook this to strip gated content in a
 * visitor-independent way. Return only the publicly readable portion of
 * `$content`; return `''` when the whole post is gated. Callbacks must not
 * depend on the current user, cookies, or session state, and must fail
 * closed (return less on any ambiguity). When nothing is gated, return the
 * content byte-for-byte unchanged: consumers detect narrowing by comparing
 * an unnecessary serialize round-trip reads as gating.
 *
 * @param mixed $string_content_the_post_s_stored_content 
 * @param WP_Post $post 
 * @return mixed The filtered value.
 */
function my_atmosphere_publishable_content_callback( $string_content_the_post_s_stored_content, WP_Post $post ) {
    // Your code here.
    return $string_content_the_post_s_stored_content;
}
add_filter( 'atmosphere_publishable_content', 'my_atmosphere_publishable_content_callback', 10, 2 );
```

## Parameters

- `$string_content_the_post_s_stored_content` Other variable names: `$post_content`
- *`WP_Post`* `$post` The post being published.

## Files

- [includes/functions.php:1277](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/functions.php#L1277)
```php
\apply_filters( 'atmosphere_publishable_content', $post->post_content, $post )
```



[← All Hooks](Hooks)
