
Filters the maximum number of posts to backfill.

Only the most recent unsynced posts (up to this limit) will
be included in each backfill run. Use 0 or -1 to backfill all.

## Auto-generated Example

```php
/**
 * Filters the maximum number of posts to backfill.
 * 
 * Only the most recent unsynced posts (up to this limit) will
 * be included in each backfill run. Use 0 or -1 to backfill all.
 *
 * @param int $limit 
 * @return int The filtered value.
 */
function my_atmosphere_backfill_limit_callback( int $limit ) {
    // Your code here.
    return $limit;
}
add_filter( 'atmosphere_backfill_limit', 'my_atmosphere_backfill_limit_callback' );
```

## Parameters

- *`int`* `$limit` Maximum number of posts. Default 10.

## Files

- [includes/wp-admin/class-settings-fields.php:432](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/wp-admin/class-settings-fields.php#L432)
```php
\apply_filters( 'atmosphere_backfill_limit', 10 )
```

- [includes/class-backfill.php:64](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/class-backfill.php#L64)
```php
\apply_filters( 'atmosphere_backfill_limit', 10 )
```



[← All Hooks](Hooks)
