
`#mention` facets.

Off by default: the comment body is third-party (commenter-supplied)
content, and mention resolution issues live DNS + HTTPS lookups to the
mentioned host, so resolving here would let an approved comment steer
the server's outbound requests at an arbitrary public host. Link and
hashtag facets, which never touch the network, are emitted regardless.
A site that trusts its (already moderated) commenters and wants their
mentions to notify can return true to opt back in.

## Auto-generated Example

```php
/**
 * `#mention` facets.
 * 
 * Off by default: the comment body is third-party (commenter-supplied)
 * content, and mention resolution issues live DNS + HTTPS lookups to the
 * mentioned host, so resolving here would let an approved comment steer
 * the server's outbound requests at an arbitrary public host. Link and
 * hashtag facets, which never touch the network, are emitted regardless.
 * A site that trusts its (already moderated) commenters and wants their
 * mentions to notify can return true to opt back in.
 *
 * @param bool       $resolve 
 * @param WP_Comment $comment 
 * @return bool The filtered value.
 */
function my_atmosphere_resolve_comment_mentions_callback( bool $resolve, WP_Comment $comment ) {
    // Your code here.
    return $resolve;
}
add_filter( 'atmosphere_resolve_comment_mentions', 'my_atmosphere_resolve_comment_mentions_callback', 10, 2 );
```

## Parameters

- *`bool`* `$resolve` Whether to resolve comment mentions. Default false.
- *`WP_Comment`* `$comment` The comment being transformed.

## Files

- [includes/transformer/class-comment.php:128](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/transformer/class-comment.php#L128)
```php
\apply_filters( 'atmosphere_resolve_comment_mentions', false, $comment )
```



[← All Hooks](Hooks)
