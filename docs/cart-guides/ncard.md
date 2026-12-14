---
title: N-Card & Clones
---

![NCard](../images/ncard.png){ align=right width="115"}
# N-Card & Clones
## N-Card, DS Linker, DS Fire Link, Ultra FlashPass EX, NeoFlash MK5, Ultra N-Card, ASNAND & ASIC Carts.

---

### Setup Guide:

=== "nrioTool (DSi)"

    Use this method on a modded DSi or DSi XL. You can copy files between the console’s SD card and the N-Card without a Slot-2 USB writer.

    1. Download `nrioTool.zip` from the [nrioTool 2.1 release](https://github.com/ApacheThunder/nrioTool/releases/tag/2.1). Extract it and copy `nrioTool.nds` and the `nrioFiles` folder to the root of the DSi SD card. Keep any backups already in `nrioFiles`.
    1. Insert the N-Card and launch `nrioTool.nds` from your SD card like any other homebrew app. Make sure it runs in **DSi mode** with SD card access.
    1. Open **Utility Menu → Check Cart**. If the filesystem is readable, use **File Browser** to back up games and saves to the SD card. Switch drives with **L** or **R**.
    1. Before changing firmware, go to **Utility Menu → Advanced NAND tools → Dump block 0**. Keep this [boot backup](https://github.com/ApacheThunder/nrioTool/blob/2.1/docs/diagnose-and-back-up.md) with your copies of the cart’s files.
    1. If `xmenu.dat` or `DSYSTEM` is missing, open **Utility Menu → Advanced NAND tools → uDisk setup → Set up stock XMenu**. nrioTool includes the menu files. If the cart already boots into XMenu, skip this step.
    1. Open **File Browser** and select a game or homebrew file on the SD card. Press **X → Copy**, switch to the N-Card, and choose **X → Paste here**. Once the copy finishes, boot the N-Card and select your game.

    ??? warning "The cart won’t boot or the filesystem won’t open"

        If nrioTool hangs at startup, hold **L** while opening it from the DSi SD card. Run **Check Cart** again and follow the [recovery guide](https://github.com/ApacheThunder/nrioTool/blob/2.1/docs/recover-a-bricked-cart.md).

        **Formatting erases the cart’s files.** Recover anything you need first. If you need to rebuild the filesystem or update uDisk, follow the [setup and formatting guide](https://github.com/ApacheThunder/nrioTool/blob/2.1/docs/update-and-format.md). Check your cart model and boot layout before using older firmware from the [N-Card archive](https://archive.flashcarts.net/N-Card/) or the [Fire Card archive](https://github.com/m4x10187/fire-card-archive).

    ??? info "Retail XuluMenu and pending saves (development builds)"

        These options require a newer build from [nrioTool’s main branch](https://github.com/ApacheThunder/nrioTool/tree/main). The 2.1 release predates these changes.

        - **Launch from SD.** Open **Utility Menu → Open XuluMenu file browser**. Press **A** on a DS or DSi-enhanced game on the N-Card. You can try this without installing firmware.
        - **Back up a pending save.** Before reopening a game menu, go to **File Browser**, switch to the N-Card and choose **X → Copy pending save**. Switch to SD and choose **X → Paste here**. This reads the standard save still held in battery-backed SRAM.
        - **Keep DS and DSi progress separate.** XuluMenu uses `.SAV` for DS games and `.dsi.SAV` for DSi-enhanced games. On first DSi launch it imports the existing DS save. Reopen XuluMenu after playing to write progress back to the cart.
        - **Boot from the cart.** To install the DS version, back up the cart first. Go to **Utility Menu → Advanced NAND tools → uDisk setup → Install retail XuluMenu**. Review the write plan and wait for verification. Hold **B** while booting the cart to open the browser.

=== "DS/DS Lite with Slot 2 Adapter"

    !!! warning
        Formatting erases the files on the N-Card. Back up your games and saves before continuing.

    1. Insert the N-Card into your DS and power it on. Format your N-Card by holding Start + Select while booting the card on your DS. If available, perform a "Full Format". If this option is not available, perform a "Quick Format". Then power off your DS.
    1. Insert your GBA Slot-2 writer device for your N-Card/clone into a DS/DS Lite, then connect the writer via USB to your PC. Power on your DS and choose USB uDisk mode if prompted. Your N-Card should now appear on your computer as a drive.
    1. Download the [N-Card uDisk v1.45 package](https://archive.flashcarts.net/N-Card/N-Card_FW_2.55_v27.zip)
    1. Open/extract the zip file, and copy *the contents* into the root of your N-Card.
    1. Switch off your DS and unplug the Slot 2 adapter.
    1. Allow your N-Card to be updated to uDisk 1.45 if prompted, then power off your DS after it's done.
    1. Insert your GBA Slot-2 writer device for your N-Card/clone into a DS/DS Lite, then connect the writer via USB to your PC. Power on your DS and choose USB uDisk mode if prompted. Your N-Card should now appear on your computer as a drive.
    1. Delete autorun1.nds and then switch off your DS and unplug the Slot 2 adapter.
    1. You can use the Slot 2 Adapter in USB uDisk mode to copy homebrew and games from your computer to the N-Card's internal storage.

=== "GodMode9i"

    !!! warning
        Formatting erases the files on the N-Card. Back up your games and saves before continuing.

    1. Download the latest release of [GodMode9i](https://github.com/DS-Homebrew/GodMode9i/releases/latest) from Github or from Universal-Updater if on a Modded 3DS. For Modded DSi consoles, download `GodMode9i.dsi` to your DSi SD card and launch it with Twilightmenu++ or AKMenu-Next.
    1. Insert the N-Card into your DSi/3DS and power it on. Format your N-Card by holding Start + Select while booting the card on your DS. If available, perform a "Full Format". If this option is not available, perform a "Quick Format". Then power off your DSi/3DS.
    1. Download the [N-Card uDisk v1.45 package](https://archive.flashcarts.net/N-Card/N-Card_FW_2.55_v27.zip)
    1. Make a folder called `NCard` on your DSi/3DS SD card, then open/extract the zip file, and copy *the contents* into the `NCard` folder on your DSi/3DS SD card.
    1. Boot up your DSi/3DS and go into GodMode9i from your chosen menu and go to the `[sd:]` option.
    1. Go into the `NCard` folder and press the L Shoulder button on `xmenu.dat` and `autorun1.nds` to select them.
    1. Press the Y button to add them to the clipboard.
    1. Press B twice to go back to the main menu, and go to the `[fat:]` option.
    1. Press the Y button and choose "Copy Files".
    1. Reboot your DSi/3DS and boot up the N-Card. Allow your N-Card to be updated to uDisk 1.45 if prompted, then power off your DSi/3DS after it's done.
    1. Boot up your DSi/3DS and go into GodMode9i from your chosen menu.
    1. Go to the `[fat:]` option and move the cursor to `autorun1.nds`. Press the X button to delete autorun1.nds and then switch off your DSi/3DS.
    1. GodMode9i can be used to copy homebrew and games from your DSi/3DS SD card to the N-Card's internal storage.
