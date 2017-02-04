Welcome to the group11_project1 wiki!

User Stories Cards:

User Story 1:

Card:

As a user, i would like to have an empty board so that i can begin my game of battle ship. 

Conversation:

To begin I should have a blank game-board and the computer should also have an empty board with ships placed on it by default.
The game board will be a 10x10 grid on which I can place ships.The color of the board should be blue.The computer board also gets the same 10x10 grid on which ships are placed by default.The color of the board will be blue. The default landing page of the game should be segregated by "Yours" & "Theirs" to represent the two sections of the game. Aircraftcarrier should have health 5, battleship 4, cruiser 3, destroyer 2, submarine 2. The computer gets the same health for all of their ships.

Confirmation:

When the web page localhost:4567 is loaded a 10x10 user game board & computer game board should load up without any errors.The computer board will have ships placed by default but are hidden to the user. 
To confirm that the computer has ships placed by default one can navigate to localhost:4567/model and look at the JSON representation of the game state. The board's color will be blue and a 10x10 grid for each will display with the appropriate "Yours" & "Theirs" section. 

_______________________________________________________________________________________________________________
User Story 2:

Card:

As a user, I would like to place my ships on the game board via the following buttons: ship, row, column, orientation & place so i may have my fleet ready to attack the opponent. 

Conversation:

Ship button should allow me to select the available ships such as Aircraftcarrier, battleship, destroyer, submarine & cruiser.
Row button should allow me to select the rows available to place(max 10.
Column button should allow me to select the columns to place (max 10).
Orientation button should allow me to select either horizontal or vertical.
Place button should allow me to complete my action of placing the ships on my game Board.

Confirmation:

Check that the ship button allows a user to select the following ships from the drop down : aircraftCarrier, battleship, destroyer, submarine & cruiser.
Check that the row button allows a user to select rows numbered 1 through 10.
Check that the column button allows a user to select columns numbered 1 through 10.
Check that the orientation button allows a user to select either horizontal or vertical orientation.
Check that the place button allows a user to place ship. Example, if aircraftCarrier with the following attributes is selected 1row, 1column, horizontal then this should translate to that particular ship being displayed at that particular location on the user Game board and the user should be able to see their placed ship on the board. This holds true for all available user ships.

________________________________________________________________________________________________________________
User Story 3:

Card:
As a user I would like to fire at an enemy board using a fire button. so I can try to sink a ship.

Conversation:
 I should also be allowed to select the appropriate row & column button to fire at a location on the computer's game board.
At the bottom of the webpage I would like a fire button.
Near the bottom of the webpage I should be allowed to select the row I want to fire at (max 10).
Near the bottom of the webpage I should be allowed to select the column I want to fire at(max 10).

Confirmation:

Check that the user is able to select the appropriate row & column and hit the fire button.
The action of firing should contain a response to the user that tells them if their action was a hit or miss.
If their action was a hit then the user should be able to see the location on the computer's game Board where the hit occurred.
If their action was a miss then a simple message stating that to the user should display.
State changes to enemy turn.
_________________________________________________________________________________________________________________

User Story 4:

Card:

As a user I would like the computer to fire at my game Board and let me know if any of my ships were hit or if the computer's shot missed so that the opponents turn will be played so i can get on with the game.

Conversation:

After I have fired my shot, the computer should get a chance to fire at my game board using the same actions that I took earlier i.e using a row & a column to fire at.
I should be notified via a message on the webpage on whether the computer's shot was a hit or miss. 
If it was a hit I should be able to see which of my ships was hit and the remaining life line it has.

Confirmation:

Check that the user gets a message on the webpage notifying them if the computer's shot was a hit or miss. This action will take place after the user has had a chance to fire their own shot.
If the computer' shot was a hit then on the user game board the appropriate ship's health should decrease by 1 and the user should be able to see which one of their ships was hit.
The game state goes back to being the users turn.






