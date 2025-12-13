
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
There are two improvements that specifically stand out with this section of the project. The first improvement is to find a more effective shuffling method that would make it much more random. A big problem we had was lines of 3 to 6 cards that didn't move in the deck. The second improvement we should look into is optimize and make the FSM less states which is definitely possible. The FSM ended up being very brute force and could be slimmed down. Another, improvement is to have it set to reshuffle for the next round so that the cards don't just repeat. 

# The Game Logic
## Results 
The Game Logic has the basic game loop of card values being added up and the ability to choose between hit or stand. There is a point system based on whether the player or the dealer wins each round. There is a way to choose the value of an ace if it comes up. The dealer is able to make decisions based on the rules of the game although it's quite basic. We had a way to look at older cards. 

In the video linked it starts by flipping all switches to show the states to check to see if it goes through the shuffle process. Then, we check the two card values in the 30-bit playerHand. After that, we hit a couple times till 20 and check every 30-bit slot to show each card number value. Then, we hit stand and let the dealer do its turn by pressing a continue button and then check its hand. After the dealer is done the far right LEDR[0] lights up to show that the player got a point. We repeat the process but don't stand and bust setting the player to zero. Then after the dealers turn the LEDR[5]  show that the dealer got a point. Note: The flashing numbers in the video is due to SW[8] bouncing between singles which is a hardware issue.  
[Game Logic Demo](https://youtube.com/shorts/xa7w8qfDdmI)

## Improvements
There are a lot of improvements for the game logic. First and foremost, the finite state machine needs really cleaned up. It is way too long and it became very unmanageable. Additionally, getting all the small edge cases to the rules of Blackjack added. We only had the bear bones rules and game loop. Finally, tying it to the shuffle making a way for it to communicate a reshuffle. 
# Summary of Final Results
## Result and Conclusion 
Overall, the final product was unfinished. We could get the VGA to depict the detailed background and the five cards for the player on the screen with no suits or numbers using Verilog on the FPGA. 

The biggest issue was implementing the VGA into the game logic. We did not do a good job at predicting the difficulty of many of the tasks and how much time it would take. In future projects, we should try to study and understand the specific elements dealt with on our project to get a better idea of how we need to break it down and how much time it will take. Additionally, another challenge was our lack of other sources and trying to build from complete scratch with the exception being the VGA and using very limited amount AI to check for logic errors. 
