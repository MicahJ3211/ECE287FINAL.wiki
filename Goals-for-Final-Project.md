The main goal for our design was to make the game Blackjack with graphics by implementing the VGA provided by Dr. Peter Jamieson. The game would be playable and respond to user inputs on the DE1-SoC chip. We broke down that goal into three different pieces:

1. Implement a VGA Controller that could read and display premade assets when needed by game logic.
2. Implement a shuffling deck program utilizing 1-port RAM on-chip memory.
3. Implement the rules of Blackjack in Verilog. 
