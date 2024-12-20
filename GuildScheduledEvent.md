what it extends

Defines the base methods and properties for all Discord guild scheduled events.
# Properties Inherited From Snowflake
| Name | Type | Description |
|-|-|-|
| client | [[Client]] | A shortcut to the client object to which this container is visible.
| createdAt |number |The Unix time in seconds at which this object was created by Discord. Additional decimal points may be present, though only the first 3 (milliseconds) should be considered accurate. Equivalent to `Date.parseSnowflake(Snowflake.id)`. |
| id |string |The Snowflake ID that can be used to identify the object. This is guaranteed to be unique except in cases where an object shares the ID of its parent. |
| parent | [Container](https://github.com/SinisterRectus/Discordia/wiki/Container)/[Client](https://github.com/SinisterRectus/Discordia/wiki/Client) | The parent object of to which this container is a child. For example, the parent of a role is the guild in which the role exists. |
| timestamp |string |The date and time at which this object was created by Discord, represented as an ISO 8601 string plus microseconds when available. Equivalent to `Date.fromSnowflake(Snowflake.id):toISO()`.
# Properties
| Name | Type | Description |
|-|-|-|
# Methods
## cancel()
Cancels the scheduled event. This cannot be undone!

_This method always does an HTTP request._

**Returns:** boolean

## setLocation(location)

| Parameter | Type |
|-|-|
| location | string |

Sets the location of the scheduled event.

## setName(name)

| Parameter | Type |
|-|-|
| name | string |

Sets the name of the scheduled event.
