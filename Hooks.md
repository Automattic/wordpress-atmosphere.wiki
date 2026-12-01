
## class-api.php

- [`atmosphere_pre_apply_writes`](atmosphere_pre_apply_writes) Short-circuits the applyWrites call before it reaches the PDS.
- [`atmosphere_pre_get_record`](atmosphere_pre_get_record) Short-circuits a getRecord read before the HTTP layer.
- [`atmosphere_pre_upload_blob`](atmosphere_pre_upload_blob) Short-circuits the uploadBlob call before it reaches the PDS.

## class-atmosphere.php

- [`atmosphere_at_tags`](atmosphere_at_tags) Filters the AT Tags emitted in the page head.
- [`atmosphere_publish_post_skipped`](atmosphere_publish_post_skipped) Fires when a post that would have been shared to Bluesky is skipped.
- [`atmosphere_publish_retry_delays`](atmosphere_publish_retry_delays) Filters the backoff ladder for transient publish/update failures.
- [`atmosphere_publishable_comment_types`](atmosphere_publishable_comment_types) Filters the comment types that may be published to Bluesky.
- [`atmosphere_publishing`](atmosphere_publishing)
- [`atmosphere_should_publish_comment`](atmosphere_should_publish_comment) Filters whether a comment should be published to Bluesky.

## class-backfill.php

- [`atmosphere_backfill_query_chunk_size`](atmosphere_backfill_query_chunk_size) Filters the page size for the paged unsynced-posts walk.

## class-base.php

- [`atmosphere_record_tags`](atmosphere_record_tags) Filters the tag list for a post's AT Protocol records.

## class-blocks.php

- [`atmosphere_register_reactions_block`](atmosphere_register_reactions_block) Filters whether to register the Bluesky reactions block.

## class-client-metadata-controller.php

- [`atmosphere_client_metadata`](atmosphere_client_metadata) Filters the OAuth client metadata served at the REST endpoint.

## class-client.php

- [`atmosphere_connected`](atmosphere_connected) Fires after an AT Protocol account is connected.
- [`atmosphere_disconnected`](atmosphere_disconnected) Fires after the AT Protocol connection is torn down.
- [`atmosphere_oauth_redirect_uri`](atmosphere_oauth_redirect_uri) Filters the OAuth redirect URI.
- [`atmosphere_reauth_required`](atmosphere_reauth_required) Fires when the connection first enters a reauth-required state.

## class-comment.php

- [`atmosphere_resolve_comment_mentions`](atmosphere_resolve_comment_mentions) `#mention` facets.
- [`atmosphere_transform_comment`](atmosphere_transform_comment) Filters the app.bsky.feed.post comment reply record before publishing.

## class-document.php

- [`atmosphere_content_parser`](atmosphere_content_parser) Filters the content parser used for site.standard.document records.
- [`atmosphere_document_content`](atmosphere_document_content) Filters the parsed content object before adding to the document record.
- [`atmosphere_document_contributors`](atmosphere_document_contributors) Filters the site.standard.document contributor list.
- [`atmosphere_document_labels`](atmosphere_document_labels) Filters the site.standard.document self-labels object.
- [`atmosphere_document_links`](atmosphere_document_links) Filters the site.standard.document links union.
- [`atmosphere_transform_document`](atmosphere_transform_document) Filters the site.standard.document record before publishing.

## class-facet.php

- [`atmosphere_mention_didweb_fallback`](atmosphere_mention_didweb_fallback) Filters whether an unresolvable handle falls back to `did:web:<handle>`.

## class-health-check.php

- [`https_local_ssl_verify`](https_local_ssl_verify) This filter is documented in wp-includes/class-wp-http-streams.php

## class-jetpack.php

- [`atmosphere_paywall_content_filters`](atmosphere_paywall_content_filters) Filters the `the_content` callbacks treated as the paywall.

## class-link.php

- [`atmosphere_link`](atmosphere_link) Filters the short link for a post.

## class-markpub.php

- [`atmosphere_html_to_markdown`](atmosphere_html_to_markdown) Filters the markdown produced from post content.

## class-mention.php

- [`atmosphere_link_mention`](atmosphere_link_mention) The display linkifier does no network lookup, so by default

## class-post-types.php

- [`atmosphere_syncable_post_types`](atmosphere_syncable_post_types) Filters the post types that support ATmosphere publishing.

## class-post.php

- [`atmosphere_is_short_form_post`](atmosphere_is_short_form_post) Filters whether the post should be treated as short-form for Bluesky.
- [`atmosphere_long_form_composition`](atmosphere_long_form_composition) Filters the long-form composition strategy for this post.
- [`atmosphere_long_form_strategy_downgraded`](atmosphere_long_form_strategy_downgraded) Fires when a long-form strategy is silently downgraded to
- [`atmosphere_post_embed`](atmosphere_post_embed) Filters the embed attached to a Bluesky post record.
- [`atmosphere_teaser_thread_posts`](atmosphere_teaser_thread_posts) Filters the default teaser-thread post texts.
- [`atmosphere_transform_bsky_post`](atmosphere_transform_bsky_post) This filter is documented in Post::transform() above.

## class-pre-publish-controller.php

- [`atmosphere_post_projection`](atmosphere_post_projection)
- [`atmosphere_pre_projection`](atmosphere_pre_projection)

## class-preview.php

- [`atmosphere_atproto_preview_transformers`](atmosphere_atproto_preview_transformers) Filters the transformers offered by the `?atproto` preview endpoint.

## class-publication.php

- [`atmosphere_publication_basic_theme`](atmosphere_publication_basic_theme) Filters the publication basicTheme object before record assembly.
- [`atmosphere_publication_labels`](atmosphere_publication_labels) Filters the site.standard.publication self-labels object.
- [`atmosphere_publication_show_in_discover`](atmosphere_publication_show_in_discover) Filters whether the publication appears in standard.site discovery.
- [`atmosphere_transform_publication`](atmosphere_transform_publication) Filters the site.standard.publication record.

## class-publisher.php

- [`atmosphere_publish_comment_result`](atmosphere_publish_comment_result) Fires after a comment publish attempt completes, with the final result.
- [`atmosphere_publish_post_result`](atmosphere_publish_post_result) Fires after a post publish attempt completes, with the final result.
- [`atmosphere_update_skipped_unsynced_post`](atmosphere_update_skipped_unsynced_post) Fires when `update_post()` skips a post that has no

## class-reaction-sync.php

- [`atmosphere_reaction_synced`](atmosphere_reaction_synced) Fires after a Bluesky reaction is synced as a WordPress comment.
- [`atmosphere_reply_backfill_batch_size`](atmosphere_reply_backfill_batch_size) Filters how many posts the automatic reply backfill checks per run.
- [`atmosphere_should_sync_reply`](atmosphere_should_sync_reply) Filters whether a reply should be synced as a WordPress comment.
- [`preprocess_comment`](preprocess_comment)

## class-reactions-controller.php

- [`atmosphere_reactions_max_items`](atmosphere_reactions_max_items)

## class-threadgate.php

- [`atmosphere_transform_threadgate`](atmosphere_transform_threadgate) Filters the app.bsky.feed.threadgate record before publishing.

## functions.php

- [`atmosphere_appview_host`](atmosphere_appview_host) Filters the base of AT Protocol appview web links.
- [`atmosphere_appview_url`](atmosphere_appview_url) Filters the fully assembled AT Protocol appview web URL.
- [`atmosphere_connection_only_mode`](atmosphere_connection_only_mode) Filters whether ATmosphere runs purely as a connection layer.
- [`atmosphere_debug_log`](atmosphere_debug_log) Filters whether an ATmosphere debug message is written to the error log.
- [`atmosphere_handle_typeahead_url`](atmosphere_handle_typeahead_url) Filters the handle typeahead endpoint used across the plugin's admin UI.
- [`atmosphere_is_post_gated`](atmosphere_is_post_gated) Filters whether a post counts as gated.
- [`atmosphere_post_render_publishable_content`](atmosphere_post_render_publishable_content) Fires after ATmosphere renders a post's publishable content.
- [`atmosphere_pre_render_publishable_content`](atmosphere_pre_render_publishable_content) Fires before ATmosphere renders a post's publishable content.
- [`atmosphere_publishable_content`](atmosphere_publishable_content) Filters the portion of a post's content that is safe to federate.
- [`atmosphere_publishable_content_cache_key`](atmosphere_publishable_content_cache_key) The default key covers the post ID and its stored content. Integrations
- [`atmosphere_reconnect_url`](atmosphere_reconnect_url) Filters where every reconnect prompt sends the reader.
- [`atmosphere_should_advertise_shortlink`](atmosphere_should_advertise_shortlink) Filters whether the record-id link is advertised as `rel=shortlink`.
- [`atmosphere_should_auto_publish`](atmosphere_should_auto_publish) Filters whether posts are automatically cross-posted to Bluesky on publish.
- [`atmosphere_should_publish_bluesky_post`](atmosphere_should_publish_bluesky_post) Filters whether a companion Bluesky feed post is published alongside the
- [`atmosphere_should_publish_comments`](atmosphere_should_publish_comments) Filters whether local WordPress comments may be published to Bluesky as replies.
- [`atmosphere_should_sync_publication`](atmosphere_should_sync_publication) Filters whether the site.standard.publication record is synced automatically.
- [`atmosphere_should_sync_reactions`](atmosphere_should_sync_reactions) Filters whether Bluesky likes and reposts are imported as comments.
- [`atmosphere_should_sync_replies`](atmosphere_should_sync_replies) Filters whether Bluesky replies are imported as comments.
- [`the_content`](the_content)
