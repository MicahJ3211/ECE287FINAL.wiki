# Implementation of the VGA
The general implementation of the VGA and its purpose was to create a most accessible way to display assets stored in memory on to the screen with modified properties. 

## vga_driver.v
The file vga_driver.v goes through each column of pixels one by one until it hits either the bottom of the screen (resetting the yPixel back to 0 and adding 1 to the xPixel) or the far right end of the screen (resetting the xPixel, bringing it back to pixel 0 x 0). It outputs this data as well as information on when the pixel is on an “active pixel” where RGB data can be put on the screen, and when the frame is done being displayed. The file contains variables for horizontal and vertical syncs, and blocks out the RGB signals when inside the blanking zones.

## vga_frame_driver.v
The file vga_frame_driver.v uses the vga_driver.v to write to a RAM slot that is fed data for the RGB colors of each pixel in the inactive buffer, while the active buffer actively uses the vga_driver and information from the RAM slot to write the colors to each pixel. It gets fed 24-bit data for the RGB, and 15-bit data for the memory address on the vga_frame memory slot by the top-level module that is taken from the asset_controller and when the_vga_draw_frame_write_a_pixel is high, it writes to the memory based on the given memory address and memory data. The file uses parameters VIRTUAL_PIXEL_WIDTH and VIRTUAL_PIXEL_HEIGHT to make the VGA operate with 160 x 120 pixels instead of 640 x 480. The reason we did this was to match the pixel size of the assets we were making using MS Paint. 

## asset_controller.v
The file asset_controller uses a series of enables and the inputs asset_assign, and multiple target x’s and y’s to read from the various mif files, and when the signal to start the FSM goes high, it goes pixel by pixel and passes the 24-bit data out of the selected memory into the top-level module to be fed into the vga_frame_driver. The file outputs a done signal for when the module is done passing along the information so that it can communicate with the main file to continue as to not cause issues with overlapping data. 

## black_jack.v (The VGA Aspect)
The file is the top file and acts as a bridge between the asset_controller and the vga_frame_driver. The file uses player_hand_size, dealer_hand_size, player_chip_size, dealer_chip_size, and different enables for the assets to feed the correct information into the asset_controller and send what it outputs to the vga_frame_driver. Additionally, it includes the FSM for the logic of the game.

In the FSM integrated with the logic states are many instances of states like this: 
```mermaid
graph TD;

SPAWN_CARD_BUFF --> SPAWN_CARD;
SPAWN_CARD --> SPAWN_SUIT_BUFF;
SPAWN_SUIT_BUFF --> SPAWN_SUIT;	
SPAWN_SUIT --> SPAWN_NUM_BUFF;
SPAWN_NUM_BUFF --> SPAWN_NUM;
```
The eight states each have a buffer and the element that it is meant to trigger the asset_controller.v to start the display process. The SPAWN_ELEMENT turns the start signal on telling the asset_controller to start the process. The buffer turns on the specific element enable to communicate what needs displayed and turns off the start from the previous asset display so that it can reset and prepare for the next instruction. 

# The Implementation of Memory
## black_jack_deck.mif
The mif file black_jack_deck establishes the deck in order. We used 6-bit buses to describe each card where two most significant bits in the front were the suits and the four least significant bits were the number value. 

Card Bits:
```
19_10 = 010011_2 

| 01 | 0011 |
|suit|number|
|club|   3  |
```
Here is a table of the binary values of each suit:

|Binary |Suit    |
| ----- | ---    |
|00     |hearts  |
|01     |clubs   |
|10     |diamonds|
|11     |spades  |

## shuffle_deck_v2.v
The file shuffle_deck_v2.v is our program for taking the data and shuffling it around in the RAM so that there is not just a deck in order. The basic process is that it will pseudo randomly generate an index and then take the card value of that index and put it in the first card address and do the same the other way around. It will run through this process 10000 times. 
The flow of the FSM looks like this (For the purpose of simplifying the diagram to the main pieces, this diagram is does not depict most buffer states that are needed to allow memory to settle. The diagram also is without the write enable states that allow for the port to write to memory):

```mermaid
graph TD;
START --> SEED_ENTER;
SEED_ENTER --> WAIT_EN;
WAIT_EN --> ASSIGN_ZERO_CARD;
ASSIGN_ZERO_CARD --> RAND_IND;
RAND_IND --> RAND_IND_CHECK;
RAND_IND_CHECK --> SET_INDEX;
SET_INDEX --> ASSIGN_RAND_CARD;
ASSIGN_RAND_CARD --> ASSIGN_RAND_MEM;
ASSIGN_RAND_MEM --> SET_IND_ZERO;
SET_IND_ZERO --> REASSIGN_ZERO_MEM;
REASSIGN_ZERO_MEM --> INC;
INC --> DONE;
INC --> ASSIGN_ZERO_CARD;
```
1. START sets everything back to zero and immediately goes into SEED_ENTER.

2. SEED_ENTER reads the inputs of 6 of the ten switches and then goes into WAIT_EN without a trigger.

3. WAIT_EN waits for an enable signal from the black_jack.v file as a trigger to start the shuffle.

4. ASSIGN_ZERO_CARD reads and stores the data from the zero index in the 1-port RAM and then goes into RAND_INT without a trigger.

5. RAND_IND generates a pseudo random number. We tried some ways of doing this but landed back onto one that was based on linear feedback shift register 
(LFSR) that shifts the left with some XORs put in to create a feeling of randomness. 
```
rand_ind <= {rand_ind[4], rand_ind[3]^rand_ind[2], rand_ind[2], rand_ind[1]^rand_ind[4], rand_ind[0], rand_ind[5]^rand_ind[0]};
```
RAND_IND goes directly into RAND_IND_CHECK without a trigger.

6. RAND_IND_CHECK checks to make sure that the number generated is higher than 52. If that is the case, then it takes the modulus of the number by 52 to change it to a value in the size. RAND_IND_CHECK goes directly into SET_INDEX without a trigger.

7. SET_INDEX sets the index for the memory to the random number. SET_INDEX goes directly into ASSIGN_RAND_CARD without a trigger.

8.ASSIGN_RAND_CARD reads the data and stores it and overwrites that data with the zero-card value. ASSIGN_RAND_CARD goes directly into ASSIGN_RAND_MEM without a trigger.

9. ASSIGN_RAND_MEM is a buffer that goes into SET_IND_ZERO which sets the index back to zero and assigns the value from the random index to zero. ASSIGN_RAND_MEM goes directly into INC without a trigger.

10. INC increments the counter keeping track of the counter. It will cycle back to ASSIGN_ZERO_CARD until it was gone through 10000 rounds and then goes to the DONE state that sends an output to black_jack.v to continue. 
# Implementation of Game Logic
## black_jack.v (The Logic Aspect)
black_jack.v had the meat of the game itself with a long FSM that went through the whole game loop. There are some changes to the official rules of Blackjack. Betting is not in our game. Instead we replaced it with a point system represented by chips. Whoever reaches five chips wins the game. Additionally, due to not finishing the project, many special cases are missing as well. 

There are four distinct sections to the FSM:

1. Starting and Initialization  
2. Player's Turn
3. Dealer's Turn
4. Who Won

### Starting and Initialization: 
This section of the FSM included a START that looked for a KEY input to start the shuffle and another KEY input to start the game.

```mermaid
graph TD;
START/WAIT_START --> SEED_ENTER;
SEED_ENTER --> START_SHUFF/WAIT_SHUFF_DONE;
START_SHUFF/WAIT_SHUFF_DONE --> START_GAME/WAIT_START_GAME;
```
1. START/WAIT_START is the first KEY[2] input to start the FSM and goes to SEED_ENTER.
2. SEED_ENTER is a state that is a stand in for a different way of inputting the seed. However, it does not do anything in the current code. It goes to START_SHUFF.
3. START_SHUFF/WAIT_SHUFF_DONE enable the shuffle_deck_v2.v to start the shuffle process and waits for it to be done before going into START_GAME.
4. START_GAME/WAIT_START_GAME waits for KEY[2] to officially start the game with the player section of the FSM.

### Player's Turn and Dealer's Turn: 
This is the part of the state machine that details the players turn every round. It gives the player two cards at the beginning and then allows them to hit or stand and checks if they busted or not.
Important registers for Player's Turn and Dealer's Turn: 
```
reg [4:0] playerT; // keeps track of total value in a single round
reg [29:0] playerHand;// keeps track of the last five cards for the VGA and debugging

reg [4:0] dealerT; // keeps track of total value in a single round
reg [29:0] dealerHand;// keeps track of the last five cards for the VGA and debugging

//playerHand and dealerHand does this by storing the 6-bits at the 6 least significant bit and pushing everything down.

playerHand <= {playerHand[23:0], current_card};

```

Here is the general diagram of this FSM for Player and Dealer(ignoring the asset_controller states for both dealer having some big differences described below):
```mermaid
graph TD;

DEAL_STEP_FIRST_CARD/DEAL_STEP_FIRST_CARD_BUFF --> DEAL_STEP_SECOND_CARD/DEAL_STEP_SECOND_CARD_BUFF/DEAL_STEP_SECOND_CARD_SETTLE;
DEAL_STEP_SECOND_CARD/DEAL_STEP_SECOND_CARD_BUFF/DEAL_STEP_SECOND_CARD_SETTLE --> CHOOSE;
DEAL_STEP_MID --> CHOOSE;
CHOOSE -->  WAIT_PHIT;
CHOOSE --> WAIT_PSTAND;
WAIT_PHIT --> DISPLAY_CARD;			
WAIT_PSTAND --> DEALER_GET;
DISPLAY_CARD --> IS_ACE;
DISPLAY_CARD --> ADD_TOTAL;
ADD_TOTAL --> IS_PBUST;
IS_PBUST --> DEALER_GET;
IS_PBUST --> INC_INDEX/INC_INDEX_BUFF;
INC_INDEX/INC_INDEX_BUFF --> DEAL_STEP_MID;
IS_ACE/WAIT_ACE_CHOICE --> IS_PBUST; 
```
1. The top of the diagram set two cards putting them into playerHand and added their values to player total (playerT). This is not in Dealer section. 
2. CHOOSE is a pivotal state. It waits for the user to choose hit (KEY[2]) or stand (KEY[1]). If stand is chosen it goes directly into. In Dealer section, the dealer chooses to hit or stand based on if they are over 17 in dealerT or not like in the official rules. If the player or dealer choose to stand their turn is over and in the players case it goes to the start of dealer's turn, DEALER_GET, and in the dealer's case it goes to check who won the round. If either hit the next card is added to their total and visually revealed to the user, DISPLAY_CARD. 
3. In DISPLAY_CARD, if it is an ace user can choose the value 11 (KEY[2]) or 1(KEY[1]). The dealers implementation of this is not finished. Otherwise, it goes to ADD_TOTAL for user and dealer. 
4. ADD_TOTAL adds the value of card to playerT and then goes to IS_PBUST.
4.IS_PBUST checks if value is over 21. If it is over 21, it goes to either DEALER_GET for player or IS_WIN for dealer signifying the end of their turn. Otherwise, it goes to INC_INDEX.
5. INC_INDEX adds 1 the memory index to allow the next loop to read the next card from memory. Then it loops to DEAL_STEP_MID for the next card choice.

### Who Won: 
The section is a very small section. IS_WIN checks if someone has reached 5 point/chips, sets all registers back to zero except for the points, and compares the total values of the dealer and the player and add to the registers playerP or dealerP based on which one is the higher score. If one has reached five points, then IS_FINAL turns a done on stating someone won. 

### The Debug Section: 
The debugger section is controlled by the left four switches on the FPGA. Here is a table of the different combinations of switches and what they show.

|SW[9:6] |Value Shown|
| -----  | ----------|
|0000    |playerT    |
|0001    |dealerT    |
|0010    |playerHand's fifth card value   |
|0011    |playerHand's fourth card value  |
|0100    |playerHand's third card value   | 
|0101    |playerHand's second card value  |
|0110    |playerHand's first card value   | 
|1000    |playerT                         |
|1001    |dealerT                         |
|1010    |dealerHand's fifth card value   |
|1011    |dealerHand's fourth card value  |
|1100    |dealerHand's third card value   |  
|1101    |dealerHand's second card value  | 
|1110    |dealerHand's first card value   |






 




