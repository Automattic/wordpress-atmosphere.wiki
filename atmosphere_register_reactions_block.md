
Filters whether to register the Bluesky reactions block.

Defaults to false when the ActivityPub plugin is active, since it
already renders these reactions. Return true to force the block on
regardless, or false to suppress it.

## Auto-generated Example

```php
/**
 * Filters whether to register the Bluesky reactions block.
 * 
 * Defaults to false when the ActivityPub plugin is active, since it
 * already renders these reactions. Return true to force the block on
 * regardless, or false to suppress it.
 *
 * @param bool $register 
 * @return bool The filtered value.
 */
function my_atmosphere_register_reactions_block_callback( bool $register ) {
    // Your code here.
    return $register;
}
add_filter( 'atmosphere_register_reactions_block', 'my_atmosphere_register_reactions_block_callback' );
```

## Parameters

- *`bool`* `$register` Whether to register the reactions block.

## Files

- [includes/class-blocks.php:53](https://github.com/Automattic/wordpress-atmosphere/blob/trunk/includes/class-blocks.php#L53)
```php
\apply_filters( 'atmosphere_register_reactions_block', $register )
```



[← All Hooks](Hooks)
