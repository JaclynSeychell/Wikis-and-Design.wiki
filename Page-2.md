# 1.  **Team and Title Details**
     
### **Team Members**
     Jaclyn Seychell
     Simon Daniel
     
### **Game Title:**  
     BattleShips


# 3. Game Screens

![Game Screen Flow Image](images/GameScreenFlow.png)
### 3.1   Intro / Splash Screen

The Intro / Splash Screen Displays the Title of the Game and the name of the game development company.

There is also an image of one battleship blowing the other to smithereens.

The Intro / Splash screen is visible to 4 seconds until auto-progressing to the Main Menu Screen.

### 3.2   Main Menu

Displays two options

       1. Quit - Closes Program
       2. New Game - Opens The Player Name Input Screen

### 3.3   Player Name Input

The Player Name input screen requests the name of the Player.

A player can also exit back to main menu from here.

Once a Player enters their name and hits enter the program progresses to the In Game Screen. 

### 3.4   In Game

In game Screen displays a horizontally bisected screen, both upper and lower halves display a grid of 10 x 10 cells.

The Upper Grid List the name of opponent (or AI if playing against the computer) above it.

The Lower Grid lists the name of the Player below it.

There is a button with "Options" that switches to the Options Screen.

When the Game is complete the program auto-progresses to the Win Screen.

### 3.5   Options

Options Menu Contains 3 Options

    1. Back - Returns to In Game Screen
    2. Quit Game - Goes to Quit Game (Y/N) Screen
    3. View High Scores - Goes to High Score Screen

### 3.6   Quit

Displays "Quit Game?"

Two options:

   1. "Y" Button - Closes Game
   2. "N" Button - Returns to Options Screen

### 3.6   Win Screen

Displays the Name of the Winner and a Congratulatory Message.

Options:

   1. Continue - Progresses to High Score Screen


### 3.7   High Score

Lists Name of Player and respective High Scores in descending order

Options:

   1. Continue - Progresses to Closing Credits Screen

### 3.8   Closing Credits

Scrolls the credits of the Game Developers

Returns to Main Menu Once Complete


### 5  Game Play

2 player turn based game.

Starting player is randomised.

At the Start of the game both players select where to place their ships on their own play grid.

Each Player takes a turn to select a cell on the opposing player's grid to fire a missile at.

If the missile is fired at a populated cell. a message appears saying "HIT" and the previously blank cell is replaced by a cell with a Red "X".

If the missile is fired at an unpopulated cell. a message appears saying "MISS" and the previously blank cell is replaced by a cell with a Blue "O".

The Game continues until one played has had all populated cells on a single Battle Ship hit with missiles.
