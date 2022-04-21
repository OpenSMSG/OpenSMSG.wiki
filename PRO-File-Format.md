This is the file format dedicated to saving SMSG Pro Golfers for championship play.

## Title
- Location: `0x0000..0x000F`
- Data Type: `Integer` 

**About:** This is a 16 byte segment which holds the title of the golfer (i.e. The "Golf Pro" text which precedes Gary Golf's name). The current max length for titles are 16 characters.

## Name
- Location: `0x0010..0x001F`
- Data type: `String`

**About:** This is a 16 byte segment which holds the (first and/or last) name of the golfer (i.e. The default name of "Gary Golf"). The current max length for names are 16 characters.

## MISC
- Location: `0x0020..0x002F`
- Data type: `int[]`

**About:** This is a 16 byte segment which holds unknown data that needs to be investigated. It is suspected that this contains golfer customization data (i.e. gender, age, attributes, etc...)

## Description/Bio
- Location `0x0020..0x022F`
- Data type: `String`

**About:** This segment holds the description and bio of each golfer. The length is currently unknown but the max seen so far is about 100 bytes<sup>‡</sup>. 

<sup>‡</sup>I haven't tested this yet but I suspect it can go as high as 512 bytes since the next known block doesn't start until offset `0x0230`.

## Phrases

- Location `0x0230..0x071B`
- Data type: `String[]`

Phrases are 15 characters (bytes) in length and can fill up to 1250 bytes.  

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