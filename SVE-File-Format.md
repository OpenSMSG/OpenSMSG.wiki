This is the file format dedicated to SMSG save games. from a cursory look there does not appear to be any sort of compression applied to these files.

## Blocks
The save format is split into various parts which I refer to as "blocks".

### Course Tiles Block

| Tile         | Hex  | Dec |
|--------------|------|-----|
| Tee Box      | 0x00 | 0   |
| Hole/Green   | 0x01 | 1   |
| Fairway      | 0x02 | 2   |
| Firm Fairway | 0x03 | 3   |
| Rough        | 0x04 | 4   |
| Deep Rough   | 0x05 | 5   |
| ???          | ???  | ??? |
| Bunker       | 0x07 | 7   |
| Waste Bunker | 0x08 | 8   |
| Pot Bunker   | 0x09 | 9   |
| Stream       | 0x0a | 10  |
| Vines????    | 0x0b | 11  |
| Rocks        | 0x0c | 12  |
| Tree #1      | 0x0d | 13  |
| Tree #2      | 0x0e | 14  |
| Tree #3      | 0x0f | 15  |
| ???          | ???  | ??? |
| Water        | 0x11 | 17  |

### Players Block
This block seems to holdd all players That will play on the course initially. Included in this is the player's:
* Profession
* Name
* 