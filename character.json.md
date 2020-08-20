| Attribute | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| velocity                  | `integer`                             |   | `5`   | Movement velocity |
| primary_weapon_velocity   | `integer`                             |   | `5`   | Movement velocity |
| secondary_weapon_velocity | `integer`                             |   | `5`   | Movement velocity |
| animation_velocity        | `integer`                             |   | `5`   | | Animation speed |
| hp                        | `integer`                             |   | `100` | Health, hit points |
| initial_position          | [initial_position](#initial_position) |   |       | Character position at the beginning |
| sounds                    | [sounds](#sounds)                     |   |       | Sound effects |
| life_bar                  | [life_bar](#life_bar)                 |   |       | Life bar settings |
| states                    | [states[]](#state)                    |   |       | Sprite list |
| hitboxes                  | [hitbox[]](#hitbox)                   |   |       | Hitboxes |
| slow                      | [slow](#slow)                         |   |       | Slow mechanics config |