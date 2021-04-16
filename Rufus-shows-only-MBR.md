# Rufus does not show GPT, only MBR.

![](https://i.imgur.com/MxmF3JL.png)

## Description: 

![problem](https://i.imgur.com/8wyrnv9.png)

You see this when your USB drive's partition table is MBR instead of GPT, this has the simple fix of simply using a built in utility called DISKPART to recreate the USB under GPT.

## Fix

1. Open the start menu and look for the `Command Prompt`, make sure to run it as administrator. 

![](https://i.imgur.com/2ZxWseV.png)

2. Type the command `diskpart` then press enter.

![](https://i.imgur.com/k07DZT4.png)

3. Type the command `list disk` then press enter. You will see your connected disks show up. 

![](https://i.imgur.com/WNWMD9t.png)

4. Type the command `select disk` followed by the number of the USB stick you are using for this.

![](https://i.imgur.com/CB0TZtz.png)

**REMINDER: ALL DATA ON THIS DISK WILL BE DELETED! **

5. Type the command `clean` then enter.

**REMINDER: ALL DATA ON THIS DISK WILL BE DELETED! **

![](https://i.imgur.com/WPs50XY.png)

6. Type the command `convert gpt` and press enter.

![](https://i.imgur.com/rzv2LtA.png)

7. After it is successfully done, close Rufus then open it again.

![](https://i.imgur.com/mWf15Rf.png)

8. Make sure that Partition scheme is "GPT, Target system is UEFI (non CSM), and that File system is "Fat32"

![](https://i.imgur.com/75tIwMC.png)

![](https://i.imgur.com/kf6W2pk.jpg)