### Stream Labs Socket.IO API

| Type | Parameters |
| :---: | :---: |
| `donation` | `"min": 1.00` Minimum donation amount. `"max": 18.12` Maximum donation amount. |
| `twitch_bits` | `"min": 25` Minimum bits. `"max": 10000` Maximum Bits. |
| `twitch_sub` | `"min": 1` Minimum months. `"max": 32` Maximum months. `"minTier": 1` Minimum sub tier. 1/2/3. `"maxTier": 3` Maximum sub tier. 1/2/3. |
| `twitch_host` | `"min": 1` Minimum viewers. `"max": 12` Maximum viewers. |
| `twitch_raid` | `"min": 7` Minimum raiders. `"max": 42` Maximum raiders. |
| `twitch_follow` |  |
| `streamlabs_merch` |  |

### Twitch IRC API

| Type | Info | Parameters |
| :---: | :---: | :---: |
| `"twitch_channel_points"` | Redemption of custom Twitch Channel Points reward | `"custom_reward_id": "custom reward id"` Must require user message. |