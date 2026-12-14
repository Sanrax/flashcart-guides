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

    1. On your computer, download [nrioTool.zip (version 2.1)](https://github.com/ApacheThunder/nrioTool/releases/download/2.1/nrioTool.zip) and extract the ZIP file.
    1. Open your DSi SD card on your computer. Copy `nrioTool.nds` and the `nrioFiles` folder directly onto the card. The **root** means the top level of the card, outside any folder. Keep any existing backups in `nrioFiles`.
    1. Copy one `.nds` game or homebrew app to the SD card as well. You’ll use it to test the cart.
    1. Eject the SD card and put it back in your DSi. Insert the N-Card and launch `nrioTool.nds` like any other homebrew app. Make sure it runs in **DSi mode** with SD card access.

    **Check your N-Card**

    Open **Utility Menu → Check Cart**. Use **Left** and **Right** to look through the results.

    - **Already see a game list when you start the cart?** Skip to **Copy your first game** below.
    - **Missing `xmenu.dat` or `DSYSTEM`?** These are the files for XMenu, the cart’s game list. If nrioTool can read the cart, open **Utility Menu → Advanced NAND tools → uDisk setup → Set up stock XMenu**. nrioTool includes the files you need.
    - **Can’t read the cart?** Stop here and open the troubleshooting section below. Formatting erases your games and saves.

    **Copy your first game**

    1. Return to nrioTool’s main menu and open **File Browser**. You’ll see two places to browse. **SD Card** is the card in your DSi. **N-Card** is the cartridge.
    1. Select **SD Card** and highlight the `.nds` file you copied earlier. Press **X** and choose **Copy**.
    1. Press **L** or **R** to switch to **N-Card**. Press **X**, choose **Paste here**, then press **A** to confirm.
    1. Wait for the copy to finish. Power off, turn the DSi back on and start the N-Card. Highlight your game in XMenu and press **A**.

    ??? warning "nrioTool freezes or can’t read the cart"

        Power off and reinsert the N-Card. Hold **L** while launching nrioTool from the SD card to open recovery. Run **Check Cart** again.

        If you can still browse the N-Card, copy your games and `.SAV` files to the SD card using the steps above with the drives reversed. Before changing firmware, use **Utility Menu → Advanced NAND tools → Dump block 0** to back up the part of the cart that starts it. Games and saves need their own backup.

        Follow the [recovery guide](https://github.com/ApacheThunder/nrioTool/blob/2.1/docs/recover-a-bricked-cart.md) if the cart won’t start. For a new or empty cart that needs formatting, follow the [setup and formatting guide](https://github.com/ApacheThunder/nrioTool/blob/2.1/docs/update-and-format.md).

    ??? info "Optional: XuluMenu and save backups in newer builds"

        The [development version of nrioTool](https://github.com/ApacheThunder/nrioTool/tree/main) adds these features after version 2.1. You can finish the steps above using the 2.1 download.

        **Try XuluMenu from the SD card.** Open **Utility Menu → Open XuluMenu file browser**. Choose a DS or DSi-enhanced game on the N-Card and press **A**. This lets you try the menu before installing it on the cart.

        **Keep your progress.** The N-Card temporarily stores your latest save in battery-backed memory. Open XuluMenu again after playing so it can write the save to a file. DS games use `.SAV`. DSi-enhanced games use `.dsi.SAV`, starting with a copy of your DS save the first time you play in DSi mode.

        **Copy a pending save.** If you want to back up that temporary save before reopening a game menu, launch nrioTool and open **File Browser**. Switch to **N-Card**, press **X** and choose **Copy pending save**. Switch to **SD Card**, press **X** and choose **Paste here**.

        **Install XuluMenu on the cart.** After [backing up the cart](https://github.com/ApacheThunder/nrioTool/blob/main/docs/diagnose-and-back-up.md), open **Utility Menu → Advanced NAND tools → uDisk setup → Install retail XuluMenu**. This installs the DS version. Review the changes and wait for verification to finish before powering off. Hold **B** when starting the cart to open the browser.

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
