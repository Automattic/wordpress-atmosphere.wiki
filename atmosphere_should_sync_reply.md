
Filters whether a reply should be synced as a WordPress comment.

Fires after the reply's target post and parent comment have been
resolved, immediately before any work that depends on the reply
being kept (author profile resolution, comment row insert,
comment-meta writes). Return false to skip the insert.

Records the plugin published itself, such as the follow-up posts
of a teaser thread, are already skipped before this filter runs.
Use case: a site that does not want replies the connected account
writes by hand on Bluesky can return false for its own DID. The
filter is intentionally policy-free upstream so consumers can
express whatever discriminator fits their publishing strategy.

## Auto-generated Example

```php
/**
 * Filters whether a reply should be synced as a WordPress comment.
 * 
 * Fires after the reply's target post and parent comment have been
 * resolved, immediately before any work that depends on the reply
 * being kept (author profile resolution, comment row insert,
 * comment-meta writes). Return false to skip the insert.
 * 
 * Records the plugin published itself, such as the follow-up posts
 * of a teaser thread, are already skipped before this filter runs.
 * Use case: a site that does not want replies the connected account
 * writes by hand on Bluesky can return false for its own DID. The
 * filter is intentionally policy-free upstream so consumers can
 * express whatever discriminator fits their publishing strategy.
 *
 * @param bool  $should 
 * @param array $notification 
 * @param int   $post_id 
 * @param int   $comment_parent 
 * @return bool The filtered value.
 */
function my_atmosphere_should_sync_reply_callback( bool $should, array $notification, int $post_id, int $comment_parent ) {
    // Your code here.
    return $should;
}
add_filter( 'atmosphere_should_sync_reply', 'my_atmosphere_should_sync_reply_callback', 10, 4 );
```

## Parameters

- *`bool`* `$should` Whether to sync this reply. Default true.
- *`array`* `$notification` Notification or synthesized own-record.
- *`int`* `$post_id` Resolved local WP post the reply targets.
- *`int`* `$comment_parent` Resolved local parent comment ID, 0 if top-level.

## Files

- [includes/class-reaction-sync.php:1505](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/class-reaction-sync.php#L1505)
```php
\apply_filters(
			'atmosphere_should_sync_reply',
			true,
			$notification,
			$post_id,
			$comment_parent
		)
```



[← All Hooks](Hooks)
