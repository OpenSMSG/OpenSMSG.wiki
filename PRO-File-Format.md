This is the file format dedicated to saving SMSG Pro Golfers for championship play and for loading into your courses.

## Title
- Location: `0x0000..0x000F`
- Data Type: `Integer` 

**About:** This is a 16 byte segment which holds the title of the golfer (i.e. The "Golf Pro" text which precedes Gary Golf's name). The current max length for titles are 16 characters.

## Name
- Location: `0x0010..0x001F`
- Data type: `String`

**About:** This is a 16 byte segment which holds the (first and/or last) name of the golfer (i.e. The default name of "Gary Golf"). The current max length for names are 16 characters.

## Customization
- Location: `0x0020..0x002F`
- Data type: `int[]`

**About:** This is a 16 byte segment which holds unknown data that needs to be investigated. It is suspected that this contains golfer customization data (i.e. gender, age, attributes, etc...)

### Character Traits `0x0021` 

**Info:** This number represents the character traits in the left column under the name info on the in-game character customization page. The values are selected in a reverse binary format. See the table below for a visual representation of

**Example:** If a golfer had a hex value of `0x13` at this location, that hex value would be equal to `10011` in binary. This would mean that the golfer had the traits of `Neat`, `Outgoing` and `Nice` (see table below).

| `Value` | Neat | Outgoing | Active | Playful | Nice |
|:-------:|:----:|:--------:|:------:|:-------:|:----:|
| `0x00`  |      |          |        |         |      |
| `0x01`  | X    |          |        |         |      |
| `0x02`  |      | X        |        |         |      |
| `0x03`  | X    | X        |        |         |      |
| `0x04`  |      |          | X      |         |      |
| `0x05`  | X    |          | X      |         |      |
| `0x06`  |      | X        | X      |         |      |
| `0x07`  | X    | X        | X      |         |      |
| `0x08`  |      |          |        | X       |      |
| `0x09`  | X    |          |        | X       |      |
| `0x0A`  |      | X        |        | X       |      |
| `0x0B`  | X    | X        |        | X       |      |
| `0x0C`  |      |          | X      | X       |      |
| `0x0D`  | X    |          | X      | X       |      |
| `0x0E`  |      | X        | X      | X       |      |
| `0x0F`  | X    | X        | X      | X       |      |
| `0x10`  |      |          |        |         | X    |
| `0x11`  | X    |          |        |         | X    |
| `0x12`  |      | X        |        |         | X    |
| `0x13`  | X    | X        |        |         | X    |
| `0x14`  |      |          | X      |         | X    |
| `0x15`  | X    |          | X      |         | X    |
| `0x16`  |      | X        | X      |         | X    |
| `0x17`  | X    | X        | X      |         | X    |
| `0x18`  |      |          |        | X       | X    |
| `0x19`  | X    |          |        | X       | X    |
| `0x1A`  |      | X        |        | X       | X    |
| `0x1B`  | X    | X        |        | X       | X    |
| `0x1C`  |      |          | X      | X       | X    |
| `0x1D`  | X    |          | X      | X       | X    |
| `0x1E`  |      | X        | X      | X       | X    |
| `0x1F`  | X    | X        | X      | X       | X    |

### Status/Age `0x0022` 
Similar to above it appears the values are selected based off of the binary value of the number in this location. Note that the values from `0x07..0x17` are the main used values since they represent only one age (young/middle aged/mature) and one relationship status (single/married). For each value with any other combination (`0x00...0x06`, `0x18..0x1F`) only one (or none) of the status/age values will be filled in. For duplicates (e.g. `0x0A..0x0B` and `0x0C..0x0F`) the lower of the values (`0x0A` and `0x0C`) will be used.

| `Value` | Young | Middle Aged | Mature | Single | Married | Divorced | Widowed | Gender |
|:-------:|:-----:|:-----------:|:------:|:------:|:-------:|:--------:|:-------:|:------:|
| `0x09`  | X     |             |        | X      |         |          |         | M      |
| `0x0A`  |       | X           |        | X      |         |          |         | M      |
| `0x0C`  |       |             | X      | X      |         |          |         | M      |
| `0x11`  | X     |             |        |        | X       |          |         | M      |
| `0x12`  |       | X           |        |        | X       |          |         | M      |
| `0x14`  |       |             | X      |        | X       |          |         | M      |
| `0x21`  | X     |             |        |        |         | X        |         | M      |
| `0x22`  |       | X           |        |        |         | X        |         | M      |
| `0x24`  |       |             | X      |        |         | X        |         | M      |
| `0x41`  | X     |             |        |        |         |          | X       | M      |
| `0x42`  |       | X           |        |        |         |          | X       | M      |
| `0x44`  |       |             | X      |        |         |          | X       | M      |
| `0x89`  | X     |             |        | X      |         |          |         | F      |
| `0x8A`  |       | X           |        | X      |         |          |         | F      |
| `0x8C`  |       |             | X      | X      |         |          |         | F      |
| `0x91`  | X     |             |        |        | X       |          |         | F      |
| `0x92`  |       | X           |        |        | X       |          |         | F      |
| `0x94`  |       |             | X      |        | X       |          |         | F      |
| `0xA1`  | X     |             |        |        |         | X        |         | F      |
| `0xA2`  |       | X           |        |        |         | X        |         | F      |
| `0xA4`  |       |             | X      |        |         | X        |         | F      |
| `0xC1`  | X     |             |        |        |         |          | X       | F      |
| `0xC2`  |       | X           |        |        |         |          | X       | F      |
| `0xC4`  |       |             | X      |        |         |          | X       | F      |

### Face Image `0x0023` 
**About:** There are 24 possible faces for your golfer to use by default. The values range from `0x00..0x17` and are laid out as follows: 

| `Value` | Category | Gender| Notes |
|:-------:| -------- |:-----:| ----- |
| `0x00`  | Standard | M/F   |       |
| `0x01`  | Standard | M/F   |       |
| `0x02`  | Standard | M/F   |       |
| `0x03`  | Standard | M/F   |       |
| `0x04`  | Standard | M/F   |       |
| `0x05`  | Standard | M/F   |       |
| `0x06`  | Standard | M/F   |       |
| `0x07`  | Standard | M/F   |       |
| `0x08`  | Standard | M/F   | This is Gary Golf's default head. |
| `0x09`  | Standard | M/F   |       |
| `0x0A`  | Standard | M/F   |       |
| `0x0B`  | Standard | M/F   |       |
| `0x0C`  | Standard | M/F   |       |
| `0x0D`  | Standard | M/F   |       |
| `0x0E`  | Standard | M/F   |       |
| `0x0F`  | Standard | M/F   |       |
| `0x10`  | Standard | M/F   |       |
| `0x11`  | Standard | M/F   |       |
| `0x12`  | Standard | M/F   |       |
| `0x13`  | Custom   | M/F   | Upload a custom `.pcx` image for this to work. |
| `0x14`  | Special  | M     |       |
| `0x15`  | Special  | M     |       |
| `0x16`  | Special  | M     | Monkey with glasses. |
| `0x17`  | Special  | M     |       |

**NOTE:** 
- Females only have the standard and custom face values (`0x00..0x13`). 
- If you modify the golfer to have a face value grater than `0x13` the save may not load. 
- Different Skin colored faces can also change the golfer's skin color regardless of the value set in the file.

### Body Type (Clothing) `0x0024` 
**Males:**
| `Value` | Sleeve Length | Pants | Socks |
| ------- | ------------- | ----- | ----- |
| `0x00`  | Long          | Long  | Short |
| `0x10`  | Short         | Long  | Long  |
| `0x20`  | Short         | Long  | Short | 
| `0x30`  | Short (Polo)  | Short | Short |

**Females:**
| `Value` | Sleeve Length | Pants | Socks |
| ------- | ------------- | ----- | ----- |
| `0x00`  | Long          | Long  | Short |
| `0x10`  | Short         | Skirt | Short |
| `0x20`  | Short         | Long  | Short | 
| `0x30`  | None          | Skirt | Short |

### Clothing Color `0x0025..0x0028` 

It seems you need a value of `0x87` at position `0x002C` in order for color customizations to work properly. If this is not present the character defaults to the traditional white top and black bottoms

| `Value` | Top Color `0x0025` | Bottom Color `0x0026` | Glove Color `0x0027` | Skin Color `0x0028` |
| ------- | ------------------ | --------------------- | -------------------- | ------------------- |
| `0x00`  | White              | Black                 | Pink                 | Pink                |
| `0x01`  | Yellow             | Blue                  | Beige                | Beige               |
| `0x02`  | Orange             | Teal                  | Brown                | Brown               |
| `0x03`  | Red                | Green                 | Black                | Black               |
| `0x04`  | Dark Red           | Light Green           | White                |                     |
| `0x05`  | Green              | Orange                |                      |                     |
| `0x06`  | Teal               | Red                   |                      |                     |
| `0x07`  | Blue               | Tan                   |                      |                     |
| `0x08`  | Purple             | Yellow                |                      |                     |
| `0x09`  | Black              | White                 |                      |                     |

### Body Type `0x002C`
| `Value` | Body Type   |
| ------- | ----------- |
| `0x87`  | Color Flag? |
| `0x8E`  | Child       |
 
## Description/Bio
- Location `0x0030..0x022F`
- Data type: `String`

**About:** This segment holds the description and bio of each golfer. The length is currently unknown but the max seen so far is about 100 bytes<sup>‡</sup>. 

<sup>‡</sup>I haven't tested this yet but I suspect it can go as high as 512 bytes since the next known block doesn't start until offset `0x0230`.

## Phrases

- Location `0x0230..0x071B`
- Data type: `String[]`

Phrases are 50 characters (bytes) in length and can fill up to 1250 bytes. 
The 20 phrase slots in the game's character edit screen are: 
<ol>
  <li>Signature saying...</li>
  <li style="color:green">Made a good shot...</li>
  <li style="color:green">Too easy shot...</li>
  <li>Hard shot...</li>
  <li>Really hard shot...</li>
  <li style="color:red">Hit bad shot...</li>
  <li style="color:red">Hit worse shot...</li>
  <li style="color:red">Almost hit by ball...</li>
  <li style="color:red">Hit a tree...</li>
  <li style="color:red">Hit into the water...</li>
  <li style="color:green">Notices scenic improvement...</li>
  <li style="color:red">Notices ugly item...</li>
  <li style="color:green">Notices animal...</li>
  <li style="color:red">Long wait at the tee...</li>
  <li style="color:red">Getting thirsty...</li>
  <li style="color:green">Found a drink...</li>
  <li style="color:red">Getting hungry...</li>
  <li style="color:green">Found some food...</li>
  <li>Getting tired..</li>
  <li style="color:green">Found a bench...</li>
</ol>

## Stats/Abilities

- Location `0x0712..0x071B`
- Data type: `String`

**About:** The golfer stats are stored as values from 0-10<sup>*</sup>. 0 being the lowest of values and 10 being the highest in-game value for each of the 10 skills.  They are stored in the following order:

| Stat Name          | Offset   | Min Value | Max Value<sup>*</sup> |
| ------------------ | -------- | --------- | --------- |
| Power Hitter       | `0x0712` | `0x00`    | `0x0F`    |
| Long Driver        | `0x0713` | `0x00`    | `0x0F`    |
| Accurate Driver    | `0x0714` | `0x00`    | `0x0F`    |
| Accurate Irons     | `0x0715` | `0x00`    | `0x0F`    |
| Accurate Putter    | `0x0716` | `0x00`    | `0x0F`    |
| Draw Shot          | `0x0717` | `0x00`    | `0x0F`    |
| Fade Shot.         | `0x0718` | `0x00`    | `0x0F`    |
| High Backspin Shot | `0x0719` | `0x00`    | `0x0F`    |
| Recovery Skills    | `0x071A` | `0x00`    | `0x0F`    |
| Luck               | `0x071B` | `0x00`    | `0x0F`    |

<sup>*</sup>There have been cases where values have been set [as high as 15](https://jztemple.tripod.com/backswing/files.htm#6).

## Head Image

- Location `0x0722..EOF`
- Data type: `String`

This last block holds the data for the PCX head image for the golfer and typically occupies the rest of the bytes in the file after an 8 byte header. The actual image data is preceded by `*PCXFILE` (`2A 50 43 58 46 494C 45` in hex) which means the image data starts at `0x072A`. The image is 140x420px and is comprised of 3 stacked and combined 140x140px images which from the top down shown the golfer happy, neutral, and mad.