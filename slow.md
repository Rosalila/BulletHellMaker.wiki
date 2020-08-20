| Attribute | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| max                | `integer` |   |     | Maximum amount of slow points |
| decrement          | `integer` |   |     | Decrement velocity of slow points when activated |
| increment          | `integer` |   |     | Increment velocity of slow when not activated |
| cooldown_increment | `integer` |   |     | After slow depletes, it get into cooldown state `cooldown_increment` sets the velocity of increment during this state. |
| bar                | [slow_bar](#slow_bar) |  |     | Slow bar settings |