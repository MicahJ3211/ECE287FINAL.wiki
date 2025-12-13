
# The VGA
## Results
By the end of the project the VGA on its own, can set target_x, target_y, asset_assign_x, asset_assign_y, and different enable signals to read from the ROM of the selected assets’ .mif files and write them to the RAM of the frame that is being displayed. In the video below is a demonstration of the background and adding a card to the screen 
[VGA Demonstration](https://youtube.com/shorts/ebO_aPva7xA?feature=share)

## Improvements
Some improvements that we would want to add are states that could reset the screen to the default background, give it a starting screen, and a win or lose screen. Additionally, adding capabilities to select the proper suit and rank from the suit_library and rank_library .mif files instead of it just displaying the first rank and any of the suits.


# The Memory and Shuffling Cards
## Results
By the end of the project, we were able to implement a 1-port RAM that could stores a deck of card represented by 6-bit buses. On top of that, we were able to create something that could manipulate and "shuffle" the deck in the RAM. Both videos use KEY[2] to show the next card in memory. The first video is a test of the initial mif file of the sorted deck. The second video is a demonstration of the shuffled deck. 
[First Video: Sorted Demo](https://youtu.be/TMjzF7LK-G8)
[Second Video: Shuffled Demo](https://youtu.be/TR0aUmIdcno)
## Improvements
There are two improvements that specifically stand out with this section of the project. The first improvement is to find a more effective shuffling method that would make it much more random. A big problem we had was lines of 3 to 6 cards that didn't move in the deck. The second improvement we should look into is optimize and make the FSM less states which is definitely possible. The FSM ended up being very brute force and could be slimmed down.

# The Game Logic

# Summary of Final Results
