## So, you found the patch
Thanks for being willing to try my patch! It means a lot, truly ;)

First, there are a couple prerequisites:
* [PvZ Gardendless 3.0.X](https://pvzge.com/en/download/) (This doesn't **NOT** work on the web version)
* [7-Zip](https://www.7-zip.org/)

### Step 1: Extracting the Patch
_(This tutorial assumes you know how to run Gardendless already. Check their wiki to install it if you havent.)_

Using 7-Zip, open the **.7z** file and extract it to `C:\Users\[USER PROFILE]\AppData\Local\com.pvzge.app\patches\jsons`, where `USER PROFILE` is the user account you're on. If you don't know this, just Google how to find it because it'll take 30 seconds.

### Step 2: Patching the Game
Once the title screen loads, press `F12` on your keyboard to open the console. If `F12` isn't on your keyboard, search up an online solution or something. From there, go to the `Console` tab if not already there and paste this line of code: `gePatcher.init()`. Now you're game should be patched!

Feel free to talk in the discussions if you're having issues.