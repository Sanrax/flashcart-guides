---
title: N-Card & Clones
---

![N-Card cartridge](../images/ncard.png){ align=right width="115"}
# N-Card & Clones

An N-Card stores games and saves inside the cartridge. To add a game, you’ll copy its `.nds` file onto the cart. Choose **one** tab below based on the equipment you have.

- **nrioTool** — You have a DSi or DSi XL that can run homebrew apps from its SD card.
- **Slot-2 USB writer** — You have a DS or DS Lite and the N-Card’s USB adapter.
- **GodMode9i** — You have a modded 3DS or DSi and want to use GodMode9i to copy files.

??? info "Is my cart covered by this guide?"

    This guide also covers DS Linker, DS Fire Link, Ultra FlashPass EX, NeoFlash MK5 and Ultra N-Card. Some carts have **ASNAND** or **ASIC** printed near the pins on the back. If yours starts a single game every time, check the [bootleg cart conversion guide](../tutorials/ncard-conversion.md) first.

### Setup Guide:

=== "nrioTool (DSi)"

    **Put nrioTool on your SD card**

    [nrioTool 2.2](https://github.com/ApacheThunder/nrioTool/releases/tag/2.2) includes XuluMenu, a menu that lets you play DS and compatible DSi-enhanced games from your N-Card. You can try it from your DSi SD card before deciding whether to install anything on the cartridge.

    1. On your computer, download [nrioTool.zip](https://github.com/ApacheThunder/nrioTool/releases/download/2.2/nrioTool.zip) and extract it.
    1. Copy `nrioTool.nds` and the `nrioFiles` folder to the **root** of your DSi SD card. That’s the top level you see when you open the card on your computer. Keep any existing backups in `nrioFiles`.
    1. If the N-Card already has a game on it, you can use that for testing. Otherwise, copy one `.nds` game file to the SD card too.
    1. Eject the SD card and put it back in your DSi. Insert the N-Card and launch `nrioTool.nds` like any other homebrew app. Make sure it runs in **DSi mode** with SD card access.

    **Check your N-Card**

    Open **Utility Menu → Check Cart**. Use **Left** and **Right** to look through the results, then press **B** to go back.

    - **The cart is readable.** If it already has a game on it, skip to **Play a game**. Otherwise, follow the copy steps below.
    - **Only `xmenu.dat` or `DSYSTEM` is missing.** These files belong to XMenu, the original game menu. You can still use the included XuluMenu. To restore the original menu, choose **Utility Menu → Advanced NAND tools → uDisk setup → Set up stock XMenu**.
    - **The cart can’t be read.** Stop here and open the troubleshooting section below. Formatting erases your games and saves.

    **Copy your first game**

    1. From nrioTool’s main menu, open **File Browser**. **SD Card** is the card in your DSi. **N-Card** is the cartridge.
    1. On **SD Card**, highlight your `.nds` file. Press **X** and choose **Copy**.
    1. Press **L** or **R** to switch to **N-Card**. Press **X**, choose **Paste here**, then press **A** to confirm.
    1. Wait for the copy to finish. Check that your file appears on the N-Card, then press **Y** to leave File Browser.

    **Play a game**

    1. Open **Utility Menu → Open XuluMenu file browser**. You should see the games on your N-Card.
    1. Highlight a game and press **A**. Once it starts, save using the game’s own menu. Wait for saving to finish before turning off your DSi.
    1. The next time you start `nrioTool.nds`, hold **B** to open XuluMenu directly. This also gives XuluMenu a chance to write your latest progress to a save file. Open the game again to check your progress.

    ??? info "How do I back up my latest save?"

        The N-Card keeps your most recent save in temporary, battery-backed memory until a game menu writes it to a file. While it’s waiting, nrioTool calls it a **pending save**.

        1. After playing, start nrioTool normally. Leave **B** released so you reach the main menu.
        1. Open **File Browser**, switch to **N-Card**, press **X** and choose **Copy pending save**.
        1. Switch to **SD Card**. Open the folder where you want your backup, press **X**, choose **Paste here** and confirm with **A**.

        If nrioTool says there’s no pending save, check the game’s folder on the N-Card. You can copy an existing save file to SD using the same steps as for a game, with the drives reversed. If nrioTool reports a blank save, keep your earlier backup.

        **Which file should I copy?** For example, `Game.nds` uses `Game.SAV` in DS mode. When you first play a compatible DSi-enhanced game in DSi mode, XuluMenu copies the existing DS save into `Game.dsi.SAV`. After that, each file keeps its own progress. Back up both if you play in both modes.

    ??? info "Optional: Start XuluMenu directly from the cartridge"

        This installs the **DS version** of XuluMenu on the N-Card. For DSi-enhanced features, keep launching XuluMenu from nrioTool on the DSi SD card.

        1. Copy your games and saves to SD. Then open **Utility Menu → Advanced NAND tools → Dump block 0** to [back up the part of the cart that starts it](https://github.com/ApacheThunder/nrioTool/blob/2.2/docs/diagnose-and-back-up.md).
        1. In **Advanced NAND tools**, open **uDisk setup → Install retail XuluMenu**. nrioTool includes the installer file.
        1. Review the changes on screen. To confirm, hold **L + R** and press **A**. Keep the console powered on until verification finishes.
        1. Power off. The next time you start the N-Card, hold **B** to open the browser.

    ??? warning "nrioTool freezes or can’t read the cart"

        Power off and reinsert the N-Card. Hold **L** while launching nrioTool from the SD card to open recovery. Run **Check Cart** again.

        If you can still browse the N-Card, copy your games and saves to the SD card first. Follow the [recovery guide](https://github.com/ApacheThunder/nrioTool/blob/2.2/docs/recover-a-bricked-cart.md) if the cart won’t start. For a new or empty cart that needs formatting, follow the [setup and formatting guide](https://github.com/ApacheThunder/nrioTool/blob/2.2/docs/update-and-format.md).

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
