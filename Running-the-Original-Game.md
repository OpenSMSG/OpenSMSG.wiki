## About
The following are directions for running the game on various operating systems. Note that Mac and Linux are largely untested or not working. Priority is to get the game to render in a window in Windows 10 for more efficient debugging.

## Windows 7/8/10
### First Steps
Upon install select your Sim Golf executable, right click it and open the properties window. From there go to the compatibility screen and set compatibility to  `Windows XP Service Pack 2`. After that the game should run fine in full screen mode.

See [this Reddit post](https://www.reddit.com/r/SimGolf/comments/euamh4/ive_figured_out_a_way_to_play_sim_golf_on_win_10/) for more trouble shooting help on Windows.
### Fullscreen
Game starts up and loads graphics however many have experienced the screen bounds increasing beyond the lower right corner of the screen. Seeing as Direct3D starts screen coordinates at the top left it appears that the game is inflating its self in that direction on purpose. The workaround to this issue is to use a DirectX/Direct3D wrapper to load the game in fullscreen with no major issues.

I used [DxWrapper](https://github.com/elishacloud/dxwrapper) by [elishacloud](https://github.com/elishacloud) on GitHub. 
1. Download a release from [here](https://github.com/elishacloud/dxwrapper/releas) .
2. Unzip and copy `dxwrapper.dll`, `dxwrapper.ini`, and `ddraw.dll` into the game directory.
3. Make sure to math the following lines in your `dxwrapper.ini`:
    - `D3d8to9                  = 1`
    - `DDrawCompat              = 1`
    - `FullScreen               = 0`
    - `ForceWindowResize        = 1`
4. Run the game and profit.

### Windowed
Currently a WIP. Using `-windowed` or `-w` in the target field of a shortcut fails to make the screen windowed.
 
## OSX/MacOS
Major graphics issues in Wine make the game virtually unplayable. Other methods are untested...

## Linux
Untested...