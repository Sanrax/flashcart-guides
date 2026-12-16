---
title: N-Card & Clones
---

![N-Card cartridge](../images/ncard.png){ align=right width="115"}
# N-Card & Clones

Your ROMs and saves go on the N-Card itself. If you have a modded DSi, DSi XL, 3DS or 2DS, you can use nrioTool to copy files between the cart and your console’s SD card.

Already have a working menu and just want to add ROMs? Go to the Transferring ROMs tab. That’s also where you’ll find the USB writer instructions for the DS and DS Lite.

??? info "Is my cart covered by this guide?"

    These steps also work for the DS Linker, DS Fire Link, Ultra FlashPass EX, NeoFlash MK5 and Ultra N-Card. Some carts have ASNAND or ASIC printed near the pins on the back.

    If your cart always boots straight into the same ROM, check the [bootleg cart conversion guide](../tutorials/ncard-conversion.md) first.

!!! tip "Check your uDisk version"

    uDisk is the software that starts your N-Card. If your version is lower than 1.45, we recommend updating it before using XuluMenu. Older versions can cause XuluMenu to freeze. If you’re already on 1.45, skip the update.

!!! warning "Before updating uDisk or installing XuluMenu"

    Back up your ROMs and saves, then plug in your console. Turning it off or removing the cart during the install can leave the cart unable to boot.

    **Formatting erases all ROMs and saves.** If your cart boots and you can browse your files, there’s no need to format it after an update.

### Setup guide

=== "nrioTool"

    nrioTool comes with XuluMenu and the uDisk 1.45 updater. Pick your console below, then open “Check your cart”.

    ???+ info "DSi or DSi XL — launch nrioTool from the SD card"

        1. Download [nrioTool.zip](https://github.com/ApacheThunder/nrioTool/releases/latest/download/nrioTool.zip) and extract it on your computer.
        1. Copy `nrioTool.nds` and the `nrioFiles` folder to the root of your SD card. Put them directly on the card, outside any other folder. Keep any backups already in `nrioFiles`.
        1. If you have a ROM you’d like to try, copy the `.nds` file to the SD card too.
        1. With the DSi off, insert the SD card and N-Card.
        1. Turn on your DSi and launch `nrioTool.nds` like any other homebrew app.

    ??? info "3DS or 2DS — launch nrioTool from the HOME Menu"

        1. Download [nrioTool.zip](https://github.com/ApacheThunder/nrioTool/releases/latest/download/nrioTool.zip) and extract it on your computer.
        1. Copy `nrioTool.cia` and the `nrioFiles` folder to the root of your SD card, outside any other folder. Keep any backups already in `nrioFiles`.
        1. With the console off, insert the SD card and N-Card. Turn it on and open FBI.
        1. Choose `SD` → `nrioTool.cia` → `Install CIA`. Press `A` to confirm.
        1. Once the install finishes, return to the HOME Menu. Unwrap the new icon if prompted, then open nrioTool.

    ??? info "Check your cart"

        Open `Utility Menu` → `Check Cart`. Use `Left` and `Right` to look through the results. Press `B` to go back.

        - If you see uDisk 1.45, you’re ready to copy ROMs or try XuluMenu.
        - If the version is lower than 1.45, back up your files and follow “Update uDisk to 1.45” below.
        - If nrioTool can’t identify the version or says it can’t update your cart, [check which carts are supported](https://github.com/ApacheThunder/nrioTool/blob/main/docs/update-and-format.md) before going any further.
        - If nrioTool can’t read the cart at all, see the Troubleshooting tab.

    ??? info "Back up ROMs and saves"

        1. Open `File Browser` from nrioTool’s main menu. Press `L` or `R` to switch to `N-Card`.
        1. Highlight a file, press `X` and choose `Copy`. If you have a pending save, use `Copy pending save` for that one.
        1. Press `L` or `R` to switch to `SD Card`. Open the folder where you want the backup, press `X` and choose `Paste here`. Confirm with `A`.
        1. Repeat for the other files you want to keep. If you see both `.SAV` and `.dsi.SAV` files, back up both.
        1. Check that the copies are on your SD card, then press `Y` to exit.

    ??? warning "Update uDisk to 1.45"

        Installing stock uDisk replaces XuluMenu on the cart. If you already have XuluMenu installed, skip this unless you want to go back to the original software.

        1. Run `Utility Menu` → `Check Cart`. If nrioTool can’t read the cart, stop and follow the [recovery guide](https://github.com/ApacheThunder/nrioTool/blob/main/docs/recover-a-bricked-cart.md).
        1. Back up your ROMs and saves using the steps above.
        1. Go to `Utility Menu` → `Advanced NAND tools` → `Dump block 0`. This backs up the part of the cart that starts it.
        1. From `Advanced NAND tools`, select `uDisk setup` → `Install stock uDisk 1.45`. If you see `No upgrade needed`, you’re done.
        1. Check what nrioTool plans to change. When prompted, hold `L + R` and press `A`. Wait for verification to finish before turning off the console.
        1. Restart nrioTool and run `Check Cart` again. Look for uDisk 1.45. Before installing XuluMenu, boot the N-Card normally and make sure you can browse your files.

    ??? info "My N-Card won’t boot into XMenu"

        If you see any of these messages when you start the cart, you may be missing some of the original XMenu files.

        > `Error:Open xmenu.dat error!`<br>
        > `please copy xmenu.dat to card!`<br>
        > `Could not find [DSYSTEM] folder ...`

        1. Open nrioTool and select `Utility Menu` → `Check Cart`.
        1. If nrioTool can read the cart and lists `xmenu.dat` or `DSYSTEM` as missing, go to `Utility Menu` → `Advanced NAND tools` → `uDisk setup` → `Set up stock XMenu`.
        1. Once it finishes, restart your console and boot the N-Card.

        If those files are all you’re missing, you don’t need to format the cart or reinstall uDisk.

    ??? info "Set up GodMode9i and restore the original XMenu"

        If you already have GodMode9i and your cart opens a ROM list, go straight to `Transferring ROMs` → `GodMode9i`.

        1. On a modded 3DS or 2DS, install GodMode9i through Universal-Updater. On a modded DSi or DSi XL, copy [GodMode9i.dsi](https://github.com/DS-Homebrew/GodMode9i/releases/latest/download/GodMode9i.dsi) to your SD card.
        1. Create a folder called `NCard` on the SD card. You can put your ROMs and homebrew `.nds` files here too.
        1. If you need XMenu, download the [N-Card uDisk 1.45 package](https://archive.flashcarts.net/N-Card/N-Card_FW_2.55_v27.zip) and extract it on your computer. Copy `xmenu.dat` and `autorun1.nds` to the `NCard` folder.
        1. Eject the SD card, put it back in the console and insert the N-Card. Open GodMode9i.

        If your cart already has a working menu, you can skip the rest of this section.

        1. Open `[sd:]` → `NCard`. Highlight `xmenu.dat` and press `L` to mark it. If you’ve seen `Need udisk version 1.45!`, mark `autorun1.nds` as well.
        1. Press `Y` to copy the marked files, then press `B` twice to get back to the drive list.
        1. Open `[fat:]` (the N-Card), press `Y` and choose `Copy Files`. Wait for the copy to finish.
        1. Restart the console and boot the N-Card. If you get `Need udisk version 1.45!` now, copy `autorun1.nds` the same way and boot the cart again.
        1. If the updater starts, follow its prompts and leave the console on until it finishes. Then reopen GodMode9i, go to `[fat:]` and press `X` on `autorun1.nds` to delete it. Leave `xmenu.dat` on the cart.

    Once you’ve checked your cart, head to Transferring ROMs to add files. If you already have ROMs on the cart, you can try XuluMenu or HBMenu Deluxe now.

=== "XuluMenu"

    If you already have nrioTool, you can try XuluMenu without downloading anything else or installing it on the cart.

    !!! info "DSi-enhanced ROMs"

        Keep your ROMs on the N-Card. For DSi features in compatible ROMs, start XuluMenu through nrioTool or open `xulumenu.dsi` from the DSi SD card. Booting XuluMenu directly from the N-Card runs it in DS mode only. DSiWare isn’t supported.

    ??? info "Launch XuluMenu through nrioTool"

        1. Open nrioTool and select `Utility Menu` → `Open XuluMenu file browser`.
        1. Choose a ROM and press `A`.

        If you save your progress, wait for saving to finish before turning off the console.

    ??? info "Launch XuluMenu directly from the DSi SD card"

        1. Download [xulumenu.zip](https://github.com/ApacheThunder/XuluMenu/releases/latest/download/xulumenu.zip) and extract it on your computer.
        1. Copy `xulumenu.dsi` to the root of your DSi SD card.
        1. Insert the SD card and N-Card. Open `xulumenu.dsi` from Unlaunch, choose a ROM and press `A`.

    ??? warning "Install XuluMenu on the N-Card"

        This lets you boot straight into XuluMenu in DS mode.

        1. In nrioTool, open `Utility Menu` → `Check Cart`. If it can’t read the cart, stop and follow the [recovery guide](https://github.com/ApacheThunder/nrioTool/blob/main/docs/recover-a-bricked-cart.md).
        1. If your uDisk version is lower than 1.45, follow “Update uDisk to 1.45” in the nrioTool tab first.
        1. Back up your ROMs and saves. You’ll find the steps in the nrioTool tab.
        1. Open `Utility Menu` → `Advanced NAND tools` → `Dump block 0` to back up the cart’s startup data.
        1. From `Advanced NAND tools`, select `uDisk setup` → `Install retail XuluMenu`.
        1. Review the changes. When prompted, hold `L + R` and press `A`. Wait for verification to finish before turning off the console.
        1. Turn the console back on. Hold `B` while starting the N-Card to open the file browser, then select a ROM and press `A`.

    ??? info "Why is my progress different in DS and DSi mode?"

        Each mode has its own save file. In DS mode, `Example.nds` uses `Example.SAV`. The first time you launch that ROM in DSi mode, XuluMenu copies your existing DS save to `Example.dsi.SAV`.

        From then on, progress in one mode won’t carry over to the other. Back up both files if you use both modes.

=== "HBMenu Deluxe"

    You can use HBMenu Deluxe to launch ROMs from the N-Card and leave the cart’s original menu in place. The downloads below are the N-Card builds.

    !!! info "DSi-enhanced ROMs"

        Leave your ROMs on the N-Card and start Deluxe from the DSi SD card or the HOME Menu on a modded 3DS or 2DS. You can launch DS ROMs and use DSi features in compatible DSi-enhanced ROMs. DSiWare isn’t supported.

    ??? info "Set up HBMenu Deluxe on a DSi or DSi XL"

        1. Download [HBMenuDeluxe-NCard.dsi](https://github.com/ApacheThunder/ntr-hb-menu/releases/latest/download/HBMenuDeluxe-NCard.dsi) and copy it to the root of your SD card.
        1. Insert the SD card and N-Card, then open `HBMenuDeluxe-NCard.dsi` from Unlaunch.
        1. Press `L` or `R` to switch to the N-Card (`fat:/`). Select a ROM and press `A`.

    ??? info "Set up HBMenu Deluxe on a modded 3DS or 2DS"

        1. Download [HBMenuDeluxe-NCard.cia](https://github.com/ApacheThunder/ntr-hb-menu/releases/latest/download/HBMenuDeluxe-NCard.cia) and copy it to the root of your SD card.
        1. With the console off, insert the SD card and N-Card. Turn it on and open FBI.
        1. Choose `SD` → `HBMenuDeluxe-NCard.cia` → `Install CIA`. Press `A` to confirm.
        1. Once the install finishes, return to the HOME Menu. Unwrap the new icon if prompted, then open HBMenu Deluxe.
        1. Press `L` or `R` to switch to the N-Card (`fat:/`). Select a ROM and press `A`.

    ??? info "Where are my saves?"

        Deluxe uses the same save files as XuluMenu. DS mode uses `.SAV` and DSi-enhanced mode uses `.dsi.SAV`. Back up both if you play in both modes.

        Wait for saving to finish before turning off the console. If you’re switching menus, open Deluxe first the next time you turn the console on so it can write your latest save to the cart.

    ??? info "The browser or my ROM won’t open"

        If another app starts automatically, hold `B` while opening Deluxe to bring up the browser.

        If a ROM won’t launch, check that you’re using the `-NCard` build and browsing `fat:/`. Some newer ROMs have compatibility issues. See the [release notes](https://github.com/ApacheThunder/ntr-hb-menu/releases).

=== "Transferring ROMs"

    Use whichever method works with the equipment you have. Your ROMs go on the N-Card as `.nds` files.

    ??? info "DSi, DSi XL, 3DS or 2DS — nrioTool File Browser"

        1. Put your ROMs on the console’s SD card and open `File Browser` in nrioTool.
        1. On `SD Card`, highlight a ROM, press `X` and choose `Copy`.
        1. Press `L` or `R` to switch to `N-Card`. Press `X`, choose `Paste here` and confirm with `A`.
        1. Once the copy finishes, press `Y` to return to the main menu.

    ??? info "GodMode9i — DSi, DSi XL, 3DS or 2DS"

        If you already use GodMode9i, you can copy ROMs straight to the N-Card without installing nrioTool.

        1. Put your `.nds` files on the console’s SD card.
        1. With the console off, insert the SD card and N-Card. Turn it on and open GodMode9i.
        1. Open `[sd:]` and find your ROMs. Press `L` to mark each one you want to copy, then press `Y`.
        1. Press `B` until you’re back at the drive list. Open `[fat:]` (the N-Card) and pick a folder for your ROMs.
        1. Press `Y` and choose `Copy Files`. Check that the files are there once the transfer finishes.

        If `[fat:]` is missing, make sure you launched GodMode9i from the SD card or HOME Menu. If it still doesn’t show up, see the GodMode9i setup instructions in the nrioTool tab.

    ??? info "DS or DS Lite — nrioTool with a Slot-2 USB writer"

        You’ll need a working N-Card and a way to launch nrioTool on your DS. If you can’t run nrioTool, use the original USB uDisk menu below.

        1. With the DS off, put the N-Card in Slot-1 and the USB writer in Slot-2 (the Game Boy Advance slot).
        1. Launch nrioTool. Once it detects the writer, choose `Utility Menu` → `Mount USB drive`.
        1. Connect the writer to your computer. Open the new drive and copy your `.nds` files onto it.
        1. Eject the drive on your computer, then press `START` on the DS to leave USB mode.

    ??? info "DS or DS Lite — original USB uDisk menu"

        1. With the DS off, insert the N-Card and Slot-2 USB writer. Connect the writer to your computer with its USB cable.
        1. Turn on the DS and choose `USB uDisk` if prompted. The N-Card should appear as a new drive on your computer.
        1. Copy any ROMs and `.SAV` files you want to keep to a folder on your computer.

        If the cart already opens a ROM list, skip to “Copy your first ROM”.

        **Set up the ROM browser**

        1. Download the [N-Card uDisk 1.45 package](https://archive.flashcarts.net/N-Card/N-Card_FW_2.55_v27.zip) and extract it on your computer.
        1. Copy `xmenu.dat` to the root of the N-Card. This is the original ROM browser.
        1. If you’ve seen `Need udisk version 1.45!`, copy `autorun1.nds` to the same place. Otherwise, try `xmenu.dat` on its own first.
        1. Eject the drive, turn off the DS and unplug the writer. Boot the N-Card. If it asks for uDisk 1.45, reconnect the writer, copy `autorun1.nds` and boot the cart again.
        1. If the updater starts, follow the prompts. Leave the DS on until it finishes.
        1. If you ran the updater, reconnect the writer and delete `autorun1.nds` from the N-Card so the update won’t run again. Keep `xmenu.dat`.

        **Copy your first ROM**

        Copy a ROM or homebrew `.nds` file to the N-Card drive. Eject the drive, turn off the DS and unplug the writer. Boot the N-Card again, select the file and press `A`.

=== "Troubleshooting"

    **Formatting erases all ROMs and saves.** If you need files from the cart, back them up before trying any repairs.

    ??? warning "nrioTool freezes or can’t read the cart"

        Turn off the console and reinsert the N-Card. Hold `L` while launching nrioTool from the SD card to open recovery, then run `Check Cart` again.

        If you can still browse the cart, copy your ROMs and saves to the SD card. If the cart won’t boot, follow the [recovery guide](https://github.com/ApacheThunder/nrioTool/blob/main/docs/recover-a-bricked-cart.md).

    ??? warning "nrioTool won’t start the update"

        Some carts show up in `Check Cart` even though nrioTool can’t update them. [Check whether your cart is supported](https://github.com/ApacheThunder/nrioTool/blob/main/docs/update-and-format.md) before trying again.

        If nrioTool asks for safe mode or a DSi patch, stop and read the [safe mode guide](https://github.com/ApacheThunder/nrioTool/blob/main/docs/safe-mode.md).

    ??? info "How do I back up my latest save?"

        The N-Card has a small battery that keeps your latest save in memory until the menu writes it to a file. nrioTool calls this a pending save. If you use XuluMenu through nrioTool, it checks for pending saves automatically the next time it starts.

        To back up a pending save right away, open nrioTool and leave XuluMenu closed.

        1. Open `File Browser` and press `L` or `R` to switch to `N-Card`.
        1. Press `X` and choose `Copy pending save`.
        1. Switch to `SD Card`, open your backup folder and choose `X` → `Paste here`. Press `A` to confirm.

        No pending save? Look in the ROM’s folder on the N-Card and copy the save file to your SD card. If you play in both DS and DSi mode, keep both `.SAV` and `.dsi.SAV` files. If nrioTool reports a blank save, keep your earlier backup.

    ??? warning "When should I format the N-Card?"

        If the cart boots and you can browse your files, you can skip formatting. If all you’re missing is `xmenu.dat` or `DSYSTEM`, see “My N-Card won’t boot into XMenu” in the nrioTool tab.

        If you can’t read the cart and still need files from it, stop and follow the [recovery guide](https://github.com/ApacheThunder/nrioTool/blob/main/docs/recover-a-bricked-cart.md). For a new cart or one you’ve already backed up, follow the [nrioTool formatting guide](https://github.com/ApacheThunder/nrioTool/blob/main/docs/update-and-format.md).

        To format through the original uDisk menu, check your backups, eject the drive and turn off the DS. Hold `Start + Select` while booting the N-Card. Choose `Full Format` if it’s available, or `Quick Format` otherwise. Let it finish before turning off the DS.

    ??? info "Where can I find firmware for a clone?"

        Check the model printed on the cart, then look it up in the [N-Card archive](https://archive.flashcarts.net/N-Card/) or the [Fire Card archive](https://github.com/m4x10187/fire-card-archive).
