## Feature
Activates state if player has given MMOItem or an MMOItem with a given minimum stat value

## Arguments
Config Arg. | Description
------------ | -------------
`hardness` | The hardness to subtract from `max-hardness`
`item_type` | The required Type of the MMOItem.
`item_id` | The required ID of the MMOItem.
`stat_name` | Name of MMOItem Stat required
`stat_value` | Minimum value of Stat required

Only use `item_type` AND `item_id` OR `stat_name` AND `stat_value`.  
Using different combinations can cause issues.