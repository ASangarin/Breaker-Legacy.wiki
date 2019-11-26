## Feature
Activates state if current time is within `min_time` and `max_time`

## Arguments
Config Arg. | Description
------------ | -------------
`hardness` | The hardness to subtract from `max-hardness`
`min_time` | The minimum time (in ticks)
`max_time` | The maximum time (in ticks)

`min_time` and `max_time` support any number between 0 and 24000, but also supports time strings.
Time strings available:
`day`, `noon`, `sunset`, `night`, `midnight` and `sunrise`