**NOTE:** This page is a WIP and is in constant update. This note will be removed when everything is sorted out.

This is the file format dedicated to SMSG save games. from a cursory look there does not appear to be any sort of compression applied to these files.

# Blocks
The save format is split into various parts which I refer to as "blocks".

## Title Block
This block is the home of the basic information about the course in text. It has a length of 100 bits and there are two parts to this which are outlined below.

**Note:** There is a hard cutoff at 100 bits (`0x64`) for this space. As a result the  'Generic Save Text` is often cut off at the end of the block.

#### Course Save File Name
The format for this is `[course name] + [save date].sve`
  
This does not appear to be the name you entered when saving the course but the system generated default name of the course. The file name can be different from this without affecting the save.

#### Generic Save Text
The text here is `Save Course for Championship\n Save Gary Golf for Championship`

## Course Information Block
This Block contains information similar to that found in the [[SRF File Format]]. This is the first block found in .SVE files and is seen when loading the course from the loading screen.

| Data Name      | Location (h) | Data Type | 
|----------------|--------------|-----------| 
| Total Yards    | `0x6C..0x6D` | UInt16    |
| Total Par      | `0x70`       | UInt8     |
| Total Holes    | `0x74`       | UInt8     |
| Fun Rating     | `0x75..0x76` | UInt16    |
| Length Skill   | `0x7D`       | UInt8     |
| Accuracy Skill | `0x81`       | UInt8     |
| Imagination    | `0x85`       | UInt8     |
| Cash           | `0x99..0x9C` | UInt32??? |
| Course type    |              |           |
| Theme used     |              |           |
| Designer name  |              |           |
| Record holder  |              |           |
| Skill rating   |              |           |


## Course Tiles Block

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


| Course Data Name | Location           | 
|------------------|--------------------|
| Tiles            | `0x2941..0x3304`   |
| Unknown          | `0x44445..0x44E08` |
| Unknown          | `0x46BC1..0x47584` |
Unknown 

## Clubhouse Players
These are the players which are currently in the clubhouse or 

## Players Block
This block seems to hold all players That will play on the course initially. Included in this is the player's:
* Profession
* Name
* 

## Misc. Block
The theme used in the course and the  

| Data Name      | Location  | Notes                                                                  |
|----------------|-----------|------------------------------------------------------------------------|
| Theme          | `0x45923` | The length of this segment is as long as the string is.                |
| Top 10 Golfers | `0x4598b` | The Length of this is the top 10 names with an empty bit between each. |