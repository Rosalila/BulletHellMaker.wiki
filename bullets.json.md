| Attribute | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| name           | `string`            | ✔ |     | Bullet unique name identifier |
| damage         | `integer`           |   | `1` | Bullet attack damage to be inflicted on impact |
| sound          | [sound](#sound)     |   |     | Sound to be played when emited |
| sprites        | [sprite[]](#sprite) |   |     | Sprite list |
| on_hit_sprites | [sprite[]](#sprite) |   |     | Sprite list to be displayed on bullet collision |
| hitboxes       | [hitbox[]](#hitbox) |   |     | Hitbox list |