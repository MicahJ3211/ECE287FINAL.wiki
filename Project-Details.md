# Implementation of the VGA
The general implementation of the VGA and its purpose was to create a most accessible way to display assets stored in memory on to the screen with modified properties. 

## File Details
### vga_driver.v
The file vga_driver.v goes through each column of pixels one by one until it hits either the bottom of the screen (resetting the yPixel back to 0 and adding 1 to the xPixel) or the far right end of the screen (resetting the xPixel, bringing it back to pixel 0 x 0). It outputs this data as well as information on when the pixel is on an “active pixel” where RGB data can be put on the screen, and when the frame is done being displayed. The file contains variables for horizontal and vertical syncs, and blocks out the RGB signals when inside the blanking zones.

### vga_frame_driver.v
The file vga_frame_driver.v uses the vga_driver.v to write to a RAM slot that is fed data for the RGB colors of each pixel in the inactive buffer, while the active buffer actively uses the vga_driver and information from the RAM slot to write the colors to each pixel. It gets fed 24-bit data for the RGB, and 15-bit data for the memory address on the vga_frame memory slot by the top-level module that is taken from the asset_controller and when the_vga_draw_frame_write_a_pixel is high, it writes to the memory based on the given memory address and memory data. The file uses parameters VIRTUAL_PIXEL_WIDTH and VIRTUAL_PIXEL_HEIGHT to make the VGA operate with 160 x 120 pixels instead of 640 x 480. The reason we did this was to match the pixel size of the assets we were making using MS Paint. 

### asset_controller.v
The file asset_controller uses a series of enables and the inputs asset_assign, and multiple target x’s and y’s to read from the various mif files, and when the signal to start the FSM goes high, it goes pixel by pixel and passes the 24-bit data out of the selected memory into the top-level module to be fed into the vga_frame_driver. The file outputs a done signal for when the module is done passing along the information so that it can communicate with the main file to continue as to not cause issues with overlapping data. 

### black_jack.v
The file is the top file and acts as a bridge between the asset_controller and the vga_frame_driver. The file uses player_hand_size, dealer_hand_size, player_chip_size, dealer_chip_size, and different enables for the assets to feed the correct information into the asset_controller and send what it outputs to the vga_frame_driver. Additionally, it includes the FSM for the logic of the game. 

# The Implementation of Memory
## black_jack_deck.mif
The mif file black_jack_deck establishes the deck in order. We used 6 bit buses to describe each card where two most significant bits in the front were the suits and the four least significant bits were the number value. 

Card Bits:
```
19_10 = 010011_2 

| 01 | 0011 |
|suit|number|
|club|   3  |
```
Here is a table of the binary values of 





