# The FPGA and On-Chip Memory
A Field-programable gate array (FPGA) is a integrated circuit able to be programmed and is not made for a set propose like other circuits. It utilizes a hardware description language (HDL) as the way to program the circuit. In our case, we used Verilog as our HDL and Quartus Prime Lite as our graphical user interface. The specific FPGA that we used for the project was a DE1-SoC chip. 

A big part of our project was using the 1-port RAM that was a part of the on-chip memory. Random access memory is a type of memory that can be both used as place to read memory and to write memory. 1-port means that there is not a way to read data and write data simultaneously; both the data going in and the data going out are riding on the same port.  

# The VGA
VGA (Video Graphics Array) is what allowed us to display things on the screen. The VGA is the link between our game on the FPGA and the monitor. It was created by IBM in 1987 originally for the PS/2 systems they developed. 

# The Rules of Blackjack
The game of Blackjack is between a player or players and the dealer. The goal of the game is two be closer to the amount 21 than the dealer. The basic game loop of Blackjack is to place a bet, get dealt two cards, and then choose whether or not to hit or stand. To hit is to take another card and see if it either sends you under or over twenty-one (which is a bust). If the player does not bust, then they can continue to hit or stand. To stand is to finish your turn, take the total as your final score, and let the dealer pick his cards. The values of the cards are their number the exceptions being, aces which can be 1 or 11, Jacks as 11, Queens as 12, Kings as 13. There are many other rules to the game but for our project we didn't focus on them such as betting rules. 
