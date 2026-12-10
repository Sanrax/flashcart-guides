---
title: Unbricking Flashcarts with Cart-Flasher
---

![No DS Card](../images/NoDSCard.png){ align=right width="160"}
# Unbricking Flashcarts with Cart Flasher
## Modded DSi & 3DS Users

!!! info "Why is This Necessary?"

    Many R4iTT based flashcarts are susceptible to flashrom corruption. In some cases, this can happen randomly during normal use, and in other cases, this can be caused by running incompatible kernels on this hardware, such as YSMenu. Unfortunately, DSTT cart commands correlate to R4iTT flashrom write commands. Executing YSMenu on an R4iTT ends up rewriting parts of the flashrom and bricks the cart.

!!! note "Bricked DEMON/DSTT Flashcarts"

    ![NOR](../images/NOR_Cart.jpg){align=right width="100"}

    Note that if a flashcart with a NOR chip is bricked, it's more likely to have bad solder joints on the NOR chip rather than being corrupt. Reflowing the NOR chip with a soldering iron and flux is very likely to fix these carts if they are bricked.

!!! warning "Modded 3DS or DSi Required"

    A modded DS family console with an SD card slot is required! This includes DSi and 3DS systems. NDS and DS Lite unfortunately would need a Slot-2 cart with Passme to load cart-flasher and the flashrom image from, so they are not a good choice.

    If your DSi/3DS console is not already modded, you will need to install CFW. See the [3DS](https://3ds.hacks.guide) or [DSi](https://dsi.cfw.guide) CFW guides for a tutorial.
    
    This process may fail and has no guarantees of working. Some carts are badly enough bricked that writing the flashrom via cart commands isn't possible. If this guide fails to restore your cart, you will need to instead use [chip programmer](./unbrick.md) method, which requires soldering.

### Unbrick Guide

#### Identifying Hardware and Choosing a Flashrom

!!! info

    We will need to grab a flashrom backup to write with cart-flasher. While not strictly required, its helpful to find out the capacity of your SPI flash chip on the PCB. Usually these carts will have either a 2MB or a 4MB flash chip, which will help you choose the correct backup to use.

1. To check the chip type and capacity, you will need to find the SPI chip on your cart.
    - [Here's an example PCB from an r4igold.cc 2013 cart.](../images/r4igold.cc_pcb.jpg "<img src="../../images/r4igold.cc_pcb.jpg" alt="R4iGold.cc" width="300">")
    - Note that some carts have multiple 8-pin chips on the board. In these cases, remember that if the chip doesn't start with `25`, then it IS NOT an SPI chip. If the cart has a NOR chip, then it does not use an 8-pin SPI flash at all.

1. In the example above, we see a WinBond `25Q16CVY05` chip on the PCB. The `25` at the front means this is a `25XX` chip.

1. The next part is `Q16`. This means the chip is 16 Mbit in capacity, which is equal to 2MB. If your chip says `Q32`, that's 32Mbit = 4MB.

1. If you're not able to take apart the cart to take a look at the PCB, you may also be able to just visually identify a matching flashcart by using the cart images in the flashrom archive, which we will use in the steps below.

1. Next, you will need to visit the [flashrom archive.](https://drive.google.com/drive/folders/10poT7I4Z2BPAnFp3QKKvsvM6toBQ5crm)

1. Choose the correct `.bin` flashrom backup for your cart in the archive. You can reference the photos to find a matching or similar PCB, and check the file size to make sure it's the correct size for your flashrom.
    - For the example we used, `R4iGold.cc Flash Backups` -> `R4iGold.cc_3DS_2013_imagedump.bin` would be a good fit.
    - If you can't find an exact match for your cart, try to find a PCB with the same flashrom size, and the same ASIC chip, then use that backup.

!!! note "Cross-Flashing"

    Some flashroms can be flashed onto similar hardware, even if it does not look identical.
    
    Currently, it is known that R4i3D carts can successfully be flashed with r4igold.cc 2MB flashrom, as long as the PCB does *NOT* have `PD901A` written on it. Carts with PD901A PCBs can use the r4dspro flashrom. R4iPlat is also compatible with the r4dspro flashrom.
    
    This technique can also be used to make carts that don't boot on stock DSi/3DS boot on stock consoles again, by using a flashrom from another cart that IS compatible with stock DSi/3DS. r4igold.cc FW7 is known to be compatible with all consoles on stock FW.

#### Cart-Flasher

1. Download the latest release of [Cart-Flasher](https://github.com/tasken/Cart-Flasher/releases/latest/download/cart_flasher.nds) and place it on your console's SD card.

1. Create a `cart-backups` folder on the SD card if it does not already exist, then place the backup `.bin` file you downloaded earlier in that folder.

1. Boot into TWiLight Menu and launch Cart-Flasher.
    - Install an `.nds` launcher on your console, like TWiLight Menu++, if one is not already installed.

1. Accept the warning by pressing `A`.

1. Select your cart in the cart list, then select `Write flash`.
    - Our example R4iTT clone, the r4igold.cc cart, would use the `R4 SDHC Dual Core` option.

1. Select your backup `.bin` file, then input the key combo to proceed.

1. Wait until the progress bar finishes, then press `A` to return to the cart list.

1. Reboot the console and see if your cart now boots.

### Troubleshooting

1. If the cart does not work after flashing, try cleaning the gold contacts on the PCB with rubbing alcohol. The DS will fail to read the cart if the contacts are dirty. Try reflashing after cleaning the cart.

1. If nothing helps, use the soldering + programmer method detailed [here](./unbrick.md).