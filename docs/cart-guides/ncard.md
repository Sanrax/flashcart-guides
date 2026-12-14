---
title: N-Card & Clones
---

![N-Card cartridge](../images/ncard.png){ align=right width="115"}
# N-Card & Clones

The N-Card stores games and saves inside the cartridge. If you have a DSi or DSi XL that can run homebrew, start with **nrioTool (DSi)**. You can play games without installing a new menu.

- **Update uDisk** if the original menu asks for version 1.45.
- Choose **XuluMenu** to install a new game menu on the cart.
- To copy games with other equipment, use **Slot-2 USB writer** (DS or DS Lite) or **GodMode9i** (modded 3DS or DSi).

??? info "Is my cart covered by this guide?"

    This guide also covers DS Linker, DS Fire Link, Ultra FlashPass EX, NeoFlash MK5 and Ultra N-Card. Some carts have **ASNAND** or **ASIC** printed near the pins on the back. If yours starts a single game every time, check the [bootleg cart conversion guide](../tutorials/ncard-conversion.md) first.

### Setup guide

=== "nrioTool (DSi)"

    **Set up nrioTool**

    1. Download [nrioTool 2.2](https://github.com/ApacheThunder/nrioTool/releases/download/2.2/nrioTool.zip) and extract the ZIP on your computer.
    1. Copy `nrioTool.nds` and the `nrioFiles` folder to the top level of your DSi SD card. Keep any backups already in `nrioFiles`.
    1. If you want to add a game, copy its `.nds` file to the SD card too.
    1. Put the SD card back in your DSi. Insert the N-Card and launch `nrioTool.nds` like any other homebrew app.
    1. Open **Utility Menu → Check Cart**. Use **Left** and **Right** to see the results, then press **B** to go back. If the cart can’t be read, see the troubleshooting section below before continuing.

    **Copy a game** (skip this if you already have one on the cart)

    1. Open **File Browser** from the main menu. On **SD Card**, highlight your game, press **X** and choose **Copy**.
    1. Press **L** or **R** to switch to **N-Card**. Press **X**, choose **Paste here** and confirm with **A**.
    1. Wait for the copy to finish, then press **Y** to return to the main menu.

    **Play a game**

    1. Choose **Utility Menu → Open XuluMenu file browser**. XuluMenu comes with nrioTool.
    1. Highlight a game and press **A**. Save in the game and wait for saving to finish before turning off the console.
    1. Next time, hold **B** while starting nrioTool. This opens XuluMenu directly so it can write your latest progress to a file.

    ??? info "How do I back up my latest save?"

        The N-Card keeps your most recent save in temporary, battery-backed memory until a game menu writes it to a file. While it’s waiting, nrioTool calls it a **pending save**.

        1. After playing, start nrioTool normally. Leave **B** released so you reach the main menu.
        1. Open **File Browser**, switch to **N-Card**, press **X** and choose **Copy pending save**.
        1. Switch to **SD Card**. Open the folder where you want your backup, press **X**, choose **Paste here** and confirm with **A**.

        If nrioTool says there’s no pending save, check the game’s folder on the N-Card. You can copy an existing save file to SD using the same steps as for a game, with the drives reversed. If nrioTool reports a blank save, keep your earlier backup.

        **Which file should I copy?** For example, `Game.nds` uses `Game.SAV` in DS mode. When you first play a compatible DSi-enhanced game in DSi mode, XuluMenu copies the existing DS save into `Game.dsi.SAV`. After that, each file keeps its own progress. Back up both if you play in both modes.

    ??? warning "nrioTool freezes or can’t read the cart"

        Power off and reinsert the N-Card. Hold **L** while launching nrioTool from the SD card to open recovery. Run **Check Cart** again.

        If you can still browse the N-Card, copy your games and saves to the SD card first. Follow the [recovery guide](https://github.com/ApacheThunder/nrioTool/blob/2.2/docs/recover-a-bricked-cart.md) if the cart won’t start. For a new or empty cart that needs formatting, follow the [setup and formatting guide](https://github.com/ApacheThunder/nrioTool/blob/2.2/docs/update-and-format.md).

=== "Update uDisk"

    uDisk is the software that starts the N-Card. Use this tab if XMenu asks for **uDisk 1.45** or you want to return to the original software. Installing stock uDisk replaces any XuluMenu installed on the cart.

    **Only missing `xmenu.dat` or `DSYSTEM`?** In nrioTool, choose **Utility Menu → Advanced NAND tools → uDisk setup → Set up stock XMenu**. You can skip the update.

    **Update to uDisk 1.45**

    Set up nrioTool using the **nrioTool (DSi)** tab first. The update is included.

    1. In nrioTool, open **Utility Menu → Check Cart**. If the cart can’t be read, stop and follow the [recovery guide](https://github.com/ApacheThunder/nrioTool/blob/2.2/docs/recover-a-bricked-cart.md).
    1. Back up your games and saves using the steps below.
    1. Open **Utility Menu → Advanced NAND tools → Dump block 0** to back up the part of the cart that starts it.
    1. In **Advanced NAND tools**, choose **uDisk setup → Install stock uDisk 1.45**. If you see **No upgrade needed**, you’re done.
    1. Review the changes. When prompted, hold **L + R** and press **A**. Keep the console on until verification finishes.
    1. Power off, restart nrioTool and run **Check Cart** again. Look for **uDisk 1.45**.

    ??? info "How do I back up games and saves?"

        1. From nrioTool’s main menu, open **File Browser**. Press **L** or **R** to switch to **N-Card**.
        1. Press **X** and choose **Copy pending save** if you have one. Otherwise, highlight a file and choose **X → Copy**.
        1. Switch to **SD Card** with **L** or **R**. Choose **X → Paste here** and confirm with **A**.
        1. Repeat for the games and saves you want to keep, including both `.SAV` and `.dsi.SAV` files. Check the copies on the SD card before continuing. Press **Y** to leave the browser.

    ??? warning "nrioTool won’t start the update"

        If nrioTool asks for safe mode or a DSi patch, stop and read the [safe mode guide](https://github.com/ApacheThunder/nrioTool/blob/2.2/docs/safe-mode.md). Some carts can be identified but can’t be updated. [Check which carts are supported](https://github.com/ApacheThunder/nrioTool/blob/2.2/docs/update-and-format.md) before continuing. Formatting erases your games and saves.

=== "XuluMenu"

    XuluMenu lets you pick a game from a list on your N-Card. It comes with nrioTool 2.2. Follow **Set up nrioTool** in the **nrioTool (DSi)** tab first.

    **Try it from the SD card**

    Open **Utility Menu → Open XuluMenu file browser**, highlight a game and press **A**. Use this method for DSi features in compatible games. You can also hold **B** while starting nrioTool.

    **Install XuluMenu on the N-Card**

    Choose this if you want to start XuluMenu directly from the cart in **DS mode**.

    1. In nrioTool, open **Utility Menu → Check Cart**. If the cart can’t be read, stop and follow the [recovery guide](https://github.com/ApacheThunder/nrioTool/blob/2.2/docs/recover-a-bricked-cart.md).
    1. If **Check Cart** shows an older stock uDisk version, follow the **Update uDisk** tab first. If you already have **1.45**, continue below.
    1. Back up your games and saves using the steps below.
    1. Open **Utility Menu → Advanced NAND tools → Dump block 0** to back up the part of the cart that starts it.
    1. In **Advanced NAND tools**, open **uDisk setup** and choose **Install retail XuluMenu**.
    1. Review the changes. When prompted, hold **L + R** and press **A**. Keep the console on until verification finishes.
    1. Power off. Turn the console back on and hold **B** while starting the N-Card to open XuluMenu. Highlight a game and press **A**.

    ??? info "How do I back up games and saves?"

        1. From nrioTool’s main menu, open **File Browser**. Press **L** or **R** to switch to **N-Card**.
        1. Press **X** and choose **Copy pending save** if you have one. Otherwise, highlight a file and choose **X → Copy**.
        1. Switch to **SD Card** with **L** or **R**. Choose **X → Paste here** and confirm with **A**.
        1. Repeat for the games and saves you want to keep, including both `.SAV` and `.dsi.SAV` files. Check the copies on the SD card before continuing. Press **Y** to leave the browser.

    ??? info "Where is my progress when I switch modes?"

        DS mode uses `Game.SAV`. The first time you play a compatible game in DSi mode, XuluMenu copies your existing DS save to `Game.dsi.SAV`. After that, each mode keeps its own progress.

=== "Slot-2 USB writer"

    Use a DS or DS Lite. The USB writer fits into **Slot-2**, the wider Game Boy Advance slot at the bottom of the console. The N-Card goes in the regular DS game slot.

    **Connect the cart to your computer**

    1. With the DS powered off, insert both the N-Card and the USB writer. Connect the writer to your computer with its USB cable.
    1. Turn on the DS and select **USB uDisk** if prompted. Look for a new drive on your computer. That drive is the N-Card.
    1. Copy any games and `.SAV` files you want to keep to a folder on your computer.

    **If the cart already opens a game list**, skip to **Copy your first game**.

    ??? warning "Only if the cart needs formatting"

        **Formatting erases everything on the cart.** If the drive won’t open and you need the files, stop and recover them first.

        After backing up, eject the drive and power off. Hold **Start + Select** while starting the N-Card. Choose **Full Format** if available, or **Quick Format** otherwise. Wait for it to finish, then reconnect the cart using the steps above.

    **Set up the game menu**

    1. Download the [N-Card uDisk 1.45 package](https://archive.flashcarts.net/N-Card/N-Card_FW_2.55_v27.zip) and extract the ZIP file.
    1. Open the N-Card drive. Copy `xmenu.dat` directly onto the drive, outside any folder. This file provides the game menu.
    1. If you’ve seen **Need udisk version 1.45!**, copy `autorun1.nds` to the same place. This file runs the updater. If you’re unsure, try `xmenu.dat` alone first. You can reconnect the writer and add the updater if that message appears.
    1. Eject the drive, power off the DS and unplug the writer. Start the N-Card. If the updater appears, follow its prompts and keep the DS powered on until it finishes.
    1. If you used the updater, reconnect the writer and open the N-Card drive. Delete **only** `autorun1.nds` so the update won’t run again. Keep `xmenu.dat`.

    **Copy your first game**

    With the N-Card drive open, copy a game or homebrew `.nds` file onto it. Eject the drive, power off and unplug the writer. Start the N-Card again. Your file should appear in the game list. Select it and press **A**.

    ??? info "Looking for firmware for a clone?"

        Check the model printed on your cart before choosing a download from the [N-Card archive](https://archive.flashcarts.net/N-Card/) or the [Fire Card archive](https://github.com/m4x10187/fire-card-archive).

=== "GodMode9i"

    GodMode9i is a file manager. In its drive list, **[sd:]** is your console’s SD card and **[fat:]** is the N-Card.

    **Get ready**

    1. On a modded 3DS, install **GodMode9i** through Universal-Updater. On a modded DSi, download [GodMode9i.dsi](https://github.com/DS-Homebrew/GodMode9i/releases/latest/download/GodMode9i.dsi) and put it on the DSi SD card.
    1. On your computer, create a folder called `NCard` on the console’s SD card. Put a game or homebrew `.nds` file in it.
    1. If your cart needs a game menu, download the [N-Card uDisk 1.45 package](https://archive.flashcarts.net/N-Card/N-Card_FW_2.55_v27.zip). Extract the ZIP and put `xmenu.dat` and `autorun1.nds` in the `NCard` folder.
    1. Eject the SD card, return it to the console and insert the N-Card. Start GodMode9i.

    **If the cart already opens a game list**, skip to **Copy your first game**.

    ??? warning "Only if the cart needs formatting"

        **Formatting erases everything on the N-Card.** To back up files, follow the copy steps below starting in **[fat:]** and paste into **[sd:]**. If you can’t open **[fat:]** and need the files, stop here.

        After backing up, power off. Hold **Start + Select** while starting the N-Card. Choose **Full Format** if available, or **Quick Format** otherwise. Wait for it to finish, power off and reopen GodMode9i.

    **Set up the game menu**

    1. Open **[sd:] → NCard**. Highlight `xmenu.dat` and press **L** to mark it. If you’ve seen **Need udisk version 1.45!**, also mark the updater, `autorun1.nds`, with **L**. If you’re unsure, try `xmenu.dat` alone first.
    1. Press **Y** to copy the marked files. Press **B** twice to return to the drive list.
    1. Open **[fat:]**, press **Y** and choose **Copy Files**. Wait for the copy to finish.
    1. Restart the console and start the N-Card. If you see **Need udisk version 1.45!**, repeat the copy steps for `autorun1.nds` and start the cart again. Once the updater opens, follow its prompts and keep the console powered on until it finishes.
    1. If you copied the updater, reopen GodMode9i and go to **[fat:]**. Highlight `autorun1.nds` and press **X** to delete it. Keep `xmenu.dat` so the game menu can start.

    **Copy your first game**

    1. In GodMode9i, open **[sd:] → NCard**. Highlight your game’s `.nds` file, press **L** to mark it, then press **Y** to copy.
    1. Press **B** twice. Open **[fat:]**, press **Y** and choose **Copy Files**.
    1. Wait for the copy to finish. Restart the console, start the N-Card and press **A** on your game.
