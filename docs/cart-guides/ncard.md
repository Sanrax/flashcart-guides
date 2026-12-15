---
title: N-Card & Clones
---

![N-Card cartridge](../images/ncard.png){ align=right width="115"}
# N-Card & Clones

The N-Card stores ROMs (`.nds` files) and saves inside the cartridge. On a modded DSi, DSi XL, 3DS or 2DS, start with **nrioTool**. To use a DS or DS Lite with a USB writer, go to **Transferring ROMs**.

!!! tip "Check your uDisk version first"

    uDisk starts the N-Card. If your version is **lower than 1.45**, we recommend updating supported carts before using XuluMenu. Older versions can cause it to freeze. If you have **1.45**, skip the update.

!!! warning "Before updating uDisk or installing XuluMenu"

    Back up your ROMs and saves before changing the cart’s software. Plug in your console and leave the cart inserted until the update or installation finishes. Interrupting it can stop the cart from starting.

    **Formatting erases all ROMs and saves.** If your cart starts and you can browse your files, you don’t need to format it after updating.

??? info "Is my cart covered by this guide?"

    This guide also covers DS Linker, DS Fire Link, Ultra FlashPass EX, NeoFlash MK5 and Ultra N-Card. Some carts have **ASNAND** or **ASIC** printed near the pins on the back. If yours starts a single ROM every time, check the [bootleg cart conversion guide](../tutorials/ncard-conversion.md) first.

### Setup guide

=== "nrioTool"

    Set up your N-Card, check its version and back up your files here. nrioTool includes the uDisk 1.45 updater and XuluMenu.

    ???+ info "DSi or DSi XL — launch nrioTool from the SD card"

        1. Open the [nrioTool releases page](https://github.com/ApacheThunder/nrioTool/releases). Under **Assets** in the latest release, download `nrioTool.zip` and extract it on your computer.
        1. Copy `nrioTool.nds` and the `nrioFiles` folder to the top level of your console’s SD card. Keep any backups already in `nrioFiles`.
        1. If you want to add a ROM, copy its `.nds` file to the SD card too.
        1. With the console off, insert the SD card and N-Card.
        1. Launch `nrioTool.nds` like any other homebrew app. Continue with **Check your cart** below.

    ??? info "3DS or 2DS — launch nrioTool from the HOME Menu"

        You’ll need **FBI** on your modded console.

        1. Open the [nrioTool releases page](https://github.com/ApacheThunder/nrioTool/releases). Under **Assets** in the latest release, download `nrioTool.zip` and extract it.
        1. Copy `nrioTool.cia` and the `nrioFiles` folder to the top level of the console’s SD card. Keep existing backups.
        1. With the console off, insert the SD card and N-Card. Turn it on and open **FBI**.
        1. Choose **SD → nrioTool.cia → Install CIA**. Press **A** to confirm and wait for installation to finish.
        1. Return to the **HOME Menu**, unwrap the icon if prompted and open **nrioTool**. Continue with **Check your cart** below.

    ??? info "Check your cart"

        1. Open **Utility Menu → Check Cart**. Use **Left** and **Right** to see the results, then press **B** to go back. If the cart can’t be read, stop and see the **Troubleshooting** tab.
        1. If **Check Cart** shows a uDisk version lower than **1.45**, open **Update uDisk to 1.45** below before continuing. If nrioTool can’t identify the version or says the update is unsupported, stop and [check compatibility](https://github.com/ApacheThunder/nrioTool/blob/main/docs/update-and-format.md).

    ??? info "Back up ROMs and saves"

        1. From nrioTool’s main menu, open **File Browser**. Press **L** or **R** to switch to **N-Card**.
        1. Press **X** and choose **Copy pending save** if you have one. Otherwise, highlight a file and choose **X → Copy**.
        1. Switch to **SD Card** with **L** or **R**. Choose **X → Paste here** and confirm with **A**.
        1. Repeat for the ROMs and saves you want to keep, including both `.SAV` and `.dsi.SAV` files. Check the copies on the SD card before continuing. Press **Y** to leave the browser.

    ??? warning "Update uDisk to 1.45"

        Use this option if your uDisk version is lower than **1.45** or you want to return to the original software. **Installing stock uDisk replaces XuluMenu on the cart.** If XuluMenu is already installed and working, skip this step.

        1. In nrioTool, open **Utility Menu → Check Cart**. If the cart can’t be read, stop and follow the [recovery guide](https://github.com/ApacheThunder/nrioTool/blob/main/docs/recover-a-bricked-cart.md).
        1. Back up your ROMs and saves using **Back up ROMs and saves** above.
        1. Open **Utility Menu → Advanced NAND tools → Dump block 0** to back up the part of the cart that starts it.
        1. In **Advanced NAND tools**, choose **uDisk setup → Install stock uDisk 1.45**. If you see **No upgrade needed**, you’re done.
        1. Review the changes. When prompted, hold **L + R** and press **A**. Keep the console on until verification finishes.
        1. Power off, restart nrioTool and run **Check Cart** again. Look for **uDisk 1.45**. Start the N-Card normally and check that you can browse your files before installing XuluMenu.

    ??? info "Restore missing XMenu files"

        **Only missing `xmenu.dat` or `DSYSTEM`?** In nrioTool, choose **Utility Menu → Advanced NAND tools → uDisk setup → Set up stock XMenu**. You can skip the update.

    ??? info "Set up GodMode9i and restore the original XMenu (optional)"

        Already have GodMode9i and a working ROM browser? Go straight to **Transferring ROMs → GodMode9i**.

        In GodMode9i’s drive list, **[sd:]** is your console’s SD card and **[fat:]** is the N-Card.

        1. On a modded 3DS or 2DS, install **GodMode9i** through Universal-Updater. On a modded DSi, download `GodMode9i.dsi` from **Assets** on the [GodMode9i releases page](https://github.com/DS-Homebrew/GodMode9i/releases) and put it on the DSi SD card.
        1. On your computer, create a folder called `NCard` on the console’s SD card. Put a ROM or homebrew app (`.nds`) in it.
        1. If your cart needs a ROM browser, download the [N-Card uDisk 1.45 package](https://archive.flashcarts.net/N-Card/N-Card_FW_2.55_v27.zip). Extract the ZIP and put `xmenu.dat` and `autorun1.nds` in the `NCard` folder.
        1. Eject the SD card, return it to the console and insert the N-Card. Start GodMode9i.

        If your cart already opens a ROM list, skip the remaining steps and go to **Transferring ROMs → GodMode9i**.

        **Set up the ROM browser**

        1. Open **[sd:] → NCard**. Highlight `xmenu.dat` and press **L** to mark it. If you’ve seen **Need udisk version 1.45!**, also mark the updater, `autorun1.nds`, with **L**. If you’re unsure, try `xmenu.dat` alone first.
        1. Press **Y** to copy the marked files. Press **B** twice to return to the drive list.
        1. Open **[fat:]**, press **Y** and choose **Copy Files**. Wait for the copy to finish.
        1. Restart the console and start the N-Card. If you see **Need udisk version 1.45!**, repeat the copy steps for `autorun1.nds` and start the cart again. Once the updater opens, follow its prompts and keep the console powered on until it finishes.
        1. If you copied the updater, reopen GodMode9i and go to **[fat:]**. Highlight `autorun1.nds` and press **X** to delete it. Keep `xmenu.dat` so the ROM browser can start.

        To add ROMs, follow **Transferring ROMs → GodMode9i**.

    Once your cart is ready, use **Transferring ROMs** to add files. Choose **XuluMenu** or **HBMenu Deluxe** to launch ROMs from the cart.

=== "XuluMenu"

    XuluMenu comes with nrioTool. Installing it on the N-Card is optional.

    !!! info "DSi-enhanced ROMs"

        Copy the ROM to the **N-Card**. To use DSi features, open XuluMenu through **nrioTool** or launch `xulumenu.dsi` from the DSi SD card. This supports DS and compatible DSi-enhanced ROMs. Starting XuluMenu directly from the N-Card runs it in **DS mode** only. **DSiWare is unsupported.**

    ??? info "Launch XuluMenu through nrioTool on your console"

        1. Start nrioTool and select **Utility Menu → Open XuluMenu file browser**.
        1. Highlight a ROM and press **A**.
        1. Save your progress and wait for saving to finish before turning off the console.

    ??? info "Launch XuluMenu directly from the DSi SD card"

        1. Open the [XuluMenu releases page](https://github.com/ApacheThunder/XuluMenu/releases). Under **Assets** in the latest release, download `xulumenu.zip` and extract it.
        1. Copy `xulumenu.dsi` to the top level of your DSi SD card. Keep your ROMs on the N-Card.
        1. Insert both cards and open `xulumenu.dsi` from Unlaunch. Select a ROM and press **A**.

    ??? warning "Install XuluMenu on the N-Card"

        Choose this if you want to start XuluMenu directly from the cart in **DS mode**.

        1. In nrioTool, open **Utility Menu → Check Cart**. If the cart can’t be read, stop and follow the [recovery guide](https://github.com/ApacheThunder/nrioTool/blob/main/docs/recover-a-bricked-cart.md).
        1. If **Check Cart** shows a uDisk version lower than **1.45**, follow **nrioTool → Update uDisk to 1.45** first. If you already have **1.45**, continue below.
        1. Back up your ROMs and saves using **Back up ROMs and saves** in the **nrioTool** tab.
        1. Open **Utility Menu → Advanced NAND tools → Dump block 0** to back up the part of the cart that starts it.
        1. In **Advanced NAND tools**, open **uDisk setup** and choose **Install retail XuluMenu**.
        1. Review the changes. When prompted, hold **L + R** and press **A**. Keep the console on until verification finishes.
        1. Power off. Turn the console back on and hold **B** while starting the N-Card to open XuluMenu. Highlight a ROM and press **A**.

    ??? info "Where is my progress when I switch modes?"

        DS mode uses `Example.SAV`. The first time you launch a compatible ROM in DSi mode, XuluMenu copies your existing DS save to `Example.dsi.SAV`. After that, each mode keeps its own progress.

=== "HBMenu Deluxe"

    Use [HBMenu Deluxe](https://github.com/ApacheThunder/ntr-hb-menu/releases) with the **-NCard** build. You can leave the cart’s existing menu in place.

    !!! info "DSi-enhanced ROMs"

        Copy the ROM to the **N-Card**. Start HBMenu Deluxe from your DSi SD card or the HOME Menu on a modded 3DS or 2DS. You can launch DS ROMs and use DSi features in compatible **DSi-enhanced ROMs**. **DSiWare is unsupported.**

    ??? info "Set up HBMenu Deluxe on a DSi or DSi XL"

        1. Open the [HBMenu Deluxe releases page](https://github.com/ApacheThunder/ntr-hb-menu/releases). Under **Assets** in the latest Deluxe release, download `HBMenuDeluxe-NCard.dsi`.
        1. Copy it to the top level of the DSi SD card. Keep your ROMs on the N-Card.
        1. Insert both cards and open `HBMenuDeluxe-NCard.dsi` from Unlaunch.
        1. Press **L** or **R** to switch to the N-Card (`fat:/`). Highlight a ROM and press **A**.

    ??? info "Set up HBMenu Deluxe on a modded 3DS or 2DS"

        You’ll need **FBI** on your console to install the app.

        1. Open the [HBMenu Deluxe releases page](https://github.com/ApacheThunder/ntr-hb-menu/releases). Under **Assets** in the latest Deluxe release, download `HBMenuDeluxe-NCard.cia`.
        1. Copy the CIA file to the top level of your console’s SD card. Keep your ROMs on the N-Card.
        1. With the console off, insert the SD card and N-Card. Turn it on and open **FBI**.
        1. Select **SD → HBMenuDeluxe-NCard.cia → Install CIA**. Press **A** to confirm and wait for the installation to finish.
        1. Return to the **HOME Menu**. Unwrap the new icon if prompted, then open **HBMenu Deluxe**.
        1. Press **L** or **R** to switch to the N-Card (`fat:/`). Highlight a ROM and press **A**.

    ??? info "Where are my saves?"

        Wait for saving to finish before turning off your console. Reopen Deluxe on your next startup so it can write your progress to a file before you switch menus.

        Deluxe and XuluMenu use `.SAV` for DS mode and `.dsi.SAV` for DSi-enhanced mode. Back up both if you play in both modes.

    ??? info "The browser or my ROM won’t open"

        If another app starts automatically, hold **B** while opening Deluxe to show the browser. Check that you selected the **-NCard** build and are browsing `fat:/`. Some newer ROMs have compatibility issues. See the [release notes](https://github.com/ApacheThunder/ntr-hb-menu/releases).

=== "Transferring ROMs"

    Choose one method based on your console and equipment.

    ??? info "DSi, DSi XL, 3DS or 2DS — nrioTool File Browser"

        1. Open **File Browser** from the main menu. On **SD Card**, highlight your ROM, press **X** and choose **Copy**.
        1. Press **L** or **R** to switch to **N-Card**. Press **X**, choose **Paste here** and confirm with **A**.
        1. Wait for the copy to finish, then press **Y** to return to the main menu.

    ??? info "GodMode9i — DSi, DSi XL, 3DS or 2DS"

        Already have GodMode9i on your console? The standard build supports the N-Card. You can copy ROMs directly without installing nrioTool.

        1. Copy your `.nds` files to the console’s SD card. If they’re already there, skip this step.
        1. With the console off, insert the SD card and N-Card. Turn it on and open GodMode9i.
        1. Open **[sd:]** (the console’s SD card) and find your ROMs. Press **L** to mark each file you want to copy, then press **Y** to copy the selection.
        1. Press **B** until you reach the drive list. Open **[fat:]** (the N-Card) and choose the folder where you want the ROMs.
        1. Press **Y**, choose **Copy Files** and wait for the transfer to finish. Check that the files appear on the N-Card before powering off.

        If **[fat:]** is missing, check that you’re using the [latest GodMode9i release](https://github.com/DS-Homebrew/GodMode9i/releases) and launched it from the console’s SD card or HOME Menu.

    ??? info "DS or DS Lite — nrioTool with a Slot-2 USB writer"

        Use a DS or DS Lite. The USB writer fits into **Slot-2**, the wider Game Boy Advance slot at the bottom of the console. The N-Card goes in Slot-1, the DS cartridge slot.

        1. With the DS off, insert both the N-Card and USB writer.
        1. Start nrioTool from your homebrew menu. When it detects the writer, select **Utility Menu → Mount USB drive**.
        1. Connect the writer to your computer. Open the new drive and copy your `.nds` files onto it.
        1. Eject the drive on your computer, then press **START** on the DS to leave USB mode.

        This needs a readable cart and a way to launch nrioTool. If you can’t start nrioTool, try the original USB menu below.

    ??? info "Alternative — original USB uDisk menu on DS or DS Lite"

        1. With the DS powered off, insert both the N-Card and the USB writer. Connect the writer to your computer with its USB cable.
        1. Turn on the DS and select **USB uDisk** if prompted. Look for a new drive on your computer. That drive is the N-Card.
        1. Copy any ROMs and `.SAV` files you want to keep to a folder on your computer.

        **If the cart already opens a ROM list**, skip to **Copy your first ROM**.

        **Set up the ROM browser**

        1. Download the [N-Card uDisk 1.45 package](https://archive.flashcarts.net/N-Card/N-Card_FW_2.55_v27.zip) and extract the ZIP file.
        1. Open the N-Card drive. Copy `xmenu.dat` directly onto the drive, outside any folder. This file provides the ROM browser.
        1. If you’ve seen **Need udisk version 1.45!**, copy `autorun1.nds` to the same place. This file runs the updater. If you’re unsure, try `xmenu.dat` alone first. You can reconnect the writer and add the updater if that message appears.
        1. Eject the drive, power off the DS and unplug the writer. Start the N-Card. If the updater appears, follow its prompts and keep the DS powered on until it finishes.
        1. If you used the updater, reconnect the writer and open the N-Card drive. Delete **only** `autorun1.nds` so the update won’t run again. Keep `xmenu.dat`.

        **Copy your first ROM**

        With the N-Card drive open, copy a ROM or homebrew app (`.nds`) onto it. Eject the drive, power off and unplug the writer. Start the N-Card again. Your file should appear in the ROM list. Select it and press **A**.

=== "Troubleshooting"

    If you need files from the cart, back them up before trying repairs. **Formatting erases all ROMs and saves.**

    ??? warning "nrioTool freezes or can’t read the cart"

        Power off and reinsert the N-Card. Hold **L** while launching nrioTool from the SD card to open recovery. Run **Check Cart** again.

        If you can still browse the N-Card, copy your ROMs and saves to the SD card first. Follow the [recovery guide](https://github.com/ApacheThunder/nrioTool/blob/main/docs/recover-a-bricked-cart.md) if the cart won’t start. For a new or empty cart that needs formatting, follow the [setup and formatting guide](https://github.com/ApacheThunder/nrioTool/blob/main/docs/update-and-format.md).

    ??? warning "nrioTool won’t start the update"

        If nrioTool asks for safe mode or a DSi patch, stop and read the [safe mode guide](https://github.com/ApacheThunder/nrioTool/blob/main/docs/safe-mode.md). Some carts can be identified but can’t be updated. [Check which carts are supported](https://github.com/ApacheThunder/nrioTool/blob/main/docs/update-and-format.md) before continuing. Formatting erases your ROMs and saves.

    ??? info "How do I back up my latest save?"

        The N-Card keeps your most recent save in temporary, battery-backed memory until a ROM browser writes it to a file. nrioTool calls this a **pending save**. XuluMenu launched through nrioTool checks for it automatically at startup. If you need a backup before then, follow these steps.

        1. After playing, start nrioTool normally.
        1. Open **File Browser**, switch to **N-Card**, press **X** and choose **Copy pending save**.
        1. Switch to **SD Card**. Open the folder where you want your backup, press **X**, choose **Paste here** and confirm with **A**.

        If nrioTool says there’s no pending save, check the ROM’s folder on the N-Card. You can copy an existing save file to SD using the same steps as for a ROM, with the drives reversed. If nrioTool reports a blank save, keep your earlier backup.

        **Which file should I copy?** For example, `Example.nds` uses `Example.SAV` in DS mode. When you first launch a compatible DSi-enhanced ROM in DSi mode, XuluMenu copies the existing DS save into `Example.dsi.SAV`. After that, each file keeps its own progress. Back up both if you play in both modes.

    ??? warning "When should I format the N-Card?"

        If the cart starts and you can browse its files, skip formatting. If only `xmenu.dat` or `DSYSTEM` is missing, use **Restore missing XMenu files** in the **nrioTool** tab.

        If you can’t read a cart that contains files you need, stop and follow the [recovery guide](https://github.com/ApacheThunder/nrioTool/blob/main/docs/recover-a-bricked-cart.md). For a new or backed-up cart, follow the [nrioTool formatting guide](https://github.com/ApacheThunder/nrioTool/blob/main/docs/update-and-format.md).

        **Original uDisk menu** — After you have verified your backups, eject the drive and power off. Hold **Start + Select** while starting the N-Card. Choose **Full Format** if available, or **Quick Format** otherwise. Wait for it to finish before powering off.

    ??? info "Looking for firmware for a clone?"

        Check the model printed on your cart before choosing a download from the [N-Card archive](https://archive.flashcarts.net/N-Card/) or the [Fire Card archive](https://github.com/m4x10187/fire-card-archive).
