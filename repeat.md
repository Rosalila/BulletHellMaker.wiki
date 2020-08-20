| Attribute | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| amount      | `integer`          | ✔ |  | Amount of times that the patterns will be repeated |
| `attribute` | `attribute's type` | ✔ |  | Attribute to be changed, e.g. in `{amount: "5", startup: "5", patterns:[..]}` patterns will be repeated 3 times, in each repetition 5 frames will be added (first will be emited on frame 0, 2nd in frame 5 and third in 10) |
| patterns | [pattern[]](#pattern) |   |  | Single bullet pattern to be changed during repetition |