This is a special type of [[SVE File Format]] which contains the game's record of the top 10 players. This file should be 1560 bytes long which is comprised of 10 "chunks" that are 156 bytes in size. Each chunk contains a record for a top 10 course in order from 1 to 10. Below is a table which represents the contents of one of these chunks.

## File Structure
| Offset | Size (Bytes) |       Content       |                                    About
|------- |:------------:| ------------------- | ------------------------------------------------------------------
| 0x0    |  16  | **Player Name**     | Name of the Pro Golfer of the course that the player controls. The size is based off the max name size found in [[PRO File format]] (15 characters with ```0x00``` at the end).
| 0x40   |  32  | **Course Name**     | This is being estimated as a 32 bit string (31 chars with ```0x00``` at the end). The course name only appears on the top course in the Top 10 Screen.
| 0x80   |   2  | **Fun Rating**       | A simple 16 bit signed integer. Unknown if ```0xffff``` is the limit. 
| 0x84   |   2  | **Skill Rating**     | A simple 16 bit signed integer which becomes **Adjusted Skill Rating** by dividing it by 10^x (where x gets the rating down to a decimal which is less than 10). There doesn't seem to be any rounding going on for the decimals. Unknown if ```0xffff``` is the limit.
| 0x88   |   2  | **Balance**          | A simple 16 bit signed integer. Unknown if ```0xffff``` is the limit.
| 0x96   |   1   | **Score Multiplier** | Score multiplier for calculating the **Course Total Score**. The byte here is one less than the actual multiplier.
| 0x98   |   4  | **Unknown**          | A constant 4 byte (32 bit) segment containing ```ff ff ff ff``` found in the last 4 bytes of each chunk. Could be a possible checksum or way for the game to know it is the end of a chunk?

## Course Total Equation
The **Course Total Score** is not stored in this file, but is a calculation based off of the following formula.
```
Total Score = (Fun Rating + (Adjusted Skill Rating * 100) + Balance) * Score Multiplier
```
It should be noted that the Score Multiplier has only been seen ranging from ```x1``` up to ```x4```. It is unsure how this changes and what limitations appear as scores get larger.