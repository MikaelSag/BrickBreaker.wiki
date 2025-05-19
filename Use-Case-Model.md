### Abstract and Highlevel Usecases:

| UC1. Player starts a new game |
|-------------------------------|
| TUCBW: The player chooses start game from the main menu. |
| TUCEW: The player loads in to level 1 and can see the click the up arrow key to begin playing message. |

| UC2. Player progresses through a level |
|----------------------------------------|
| TUCBW: The player breaks the key brick and clicks the start next level button |
| TUCEW: The player loads in to the next level and can see the click the up arrow key to begin playing message. |

| UC3. Player hits the ball with the paddle |
|------------------------------------------------------|
| TUCBW: The player moves the paddle |
| TUCEW: The player bounces the ball off of the paddle |

| UC4. Player misses the ball |
|---------------------------------------------------------------------------------|
| TUCBW: The player moves the paddle away from the ball |
| TUCEW: The player misses the ball and it falls off the screen deducting one of their lives |

| UC5. Player begins a new game or level |
|--------------------------------|
| TUCBW: The player presses the up arrow key to release the ball from the paddle |
| TUCEW: The ball unsticks from the paddle and the player begins playing the game |

| UC6. Player breaks a brick |
|--------------------------------|
| TUCBW: The player launches or bounces the ball, and it collides with a brick. |
| TUCEW: The player can see the brick break (removed from the screen) and their progress. |

| UC7. Player accesses game help |
|------------------------|
| TUCBW: The player is unsure of a game mechanic. |
| TUCEW: The player can resolve their confusion after reading the help/instructions page. |

| UC8. Player wants to save their progress |
|------------------------------------------|
| TUCBW: The player clicks the register button. |
| TUCEW: The player can log in to their account and view their progress and high score. |

### Usecase text (Expanded) using the two-column format

| UC1. Player starts a new game |
|-------------------------------|
| Preconditions: The player is at the main menu and is not in an ongoing game. |

| Actor: Player | System: Brick Breaker Game |
|---------------|----------------------------|
| 1- TUCBW The player chooses start game from the main menu | 2- Game transitions to the first level <br> 3- Game initializes the ball and paddle |
| 4 The player is presented with a message "Press the up arrow to begin playing" |

| Postconditions: The game is now in active gameplay mode, with the first level loaded |
|--------------------------------------------------------------------------------------|

| UC2. Player progresses through a level |
|----------------------------------------|
| Preconditions: The player is in an active game and they break the key brick |

| Actor: Player | System: Brick Breaker Game |
|---------------|----------------------------|
| 1- TUCBW: The player breaks the key brick and clicks the start next level button | 2- Game transitions to the next level <br> 3- Game initialized the ball and paddle |
| 4a. The player is presented with the message "Press the up arrow to begin playing" 4b. The player is finishes the last level and is shown a victory screen before returning to the main menu <br>|

| Postconditions: The player is loaded into the next level and the ball and paddle are initialized or the game is over |
|----------------------------------------------------------------------------------------------------------------------|

| UC3. Player hits the ball with the paddle |
|-------------------------------------------|
| Preconditions: The player is in an ongoing game | 

| Actor: Player | System: Brick Breaker Game |
|---------------|----------------------------|
| 1- TUCBW: The player moves the paddle | 2- The ball bounces off the paddle and moves in the opposite vertical and horizontal direction 3a. The ball collides with a brick 3b. The ball collides with the boundaries of the map |

| Postconditions: The ball is still in the game space and the game is still ongoing |
|-----------------------------------------------------------------------------------|

| UC4. Player misses the ball |
|-----------------------------|
| Preconditions: The player is in an ongoing game |

| Actor: Player | System: Brick Breaker Game |
|---------------|----------------------------|
| 1- TUCBW: The player moves the paddle away from the ball | 2- The ball falls past the paddle and goes outside the boundaries 3a.- If the player has more than one life a life is deducted. 3a.- If the player has one life left the game ends.|
| 4. The ball is reset to the paddle and the player can press space to unstick the ball and continue the game. |

| Postconditions: The Ball is reset and stuck to the paddle, and a life is deducted from the UI|
|----------------------------------------------------------------------------------------------|

| UC5. Player begins a new game or level |
|----------------------------------------|
| Preconditions: The game's current level has been completed or the game is at the main menu |

| Actor: Player | System: Brick Breaker Game |
|---------------|----------------------------|
| 1- (TUCBW) The player presses the up arrow key to release the ball from the paddle. | 2- Game verifies that the current state is the beginning of a level or beginning of a life. 3 The ball is unstuck from the paddle and begins moving vertically | 4. The player can begin playing the game | 

| Postconditions: The game is in a playable state and the ball is moving |
|------------------------------------------------------------------------|

| UC6. Player breaks a brick |
|----------------------------|
| Preconditions: The game is ongoing and the player still has at least one life left. The player has launched or bounced the ball, and it is moving toward the bricks. |

| Actor: Player | System: Brick Breaker Game |
|---------------|----------------------------|
| 1- (TUCBW) The player launches or bounces the ball by positioning the paddle for collision. | 2- Game verifies if the brick should break. <br> 2a. If the brick is a regular brick, it breaks. <br> 2b. If the brick is the key brick, the game increments its hit count and updates its visual appearance by marking it as cracked. <br> 2b.i. If it has been hit thrice, it breaks and is removed from the screen. <br> 2b.ii. If it has been hit less than three times, it remains on screen with an updated visual marker (crack) showing the remaining hits needed to break it. |
| 3- The player is informed of their progress. <br> 3a. If the broken brick was the last one remaining in the brick layout, the player can see that they’ve progressed to the next level. <br> 3b. If the brick layout was not cleared, the game continues and the player sees the bricks left for them to break to move on to the next level. |  |

| Postconditions: The game transitions to the next level (if all bricks cleared) or continues. |
|----------------------------------------------------------------------------------------------|

| UC7. Player needs help |
|------------------------|
| Preconditions: The player is at the pause menu or main menu |

| Actor: Player | System: Brick Breaker Game |
|--------------|----------------------------|
| 1- (TUCBW) The player is unsure of a game mechanic. 2- The player clicks the help button at the main or pause menu | 3- The game displays a list of instructions and a detailed explanation of how the game is played | 4a. The player's issue is resolved and they now understand the game's mechanics 4b. The player is still unsure of a game mechanic |

| Postconditions: The player is presented with a list of instructions and a detailed description of the game's mechanics |
|------------------------------------------------------------------------------------------------------------------------|

| UC8. Player wants to save their progress |
|------------------------------------------|
| Preconditions: The player is at the main menu and not in an ongoing game |

| Actor: Player | System: Game |
|---------------|--------------|
| 1-(TUCBW) The player clicks the register button. | 2- The game presents the player with text boxes to create a unique username and password. 3a. The player's login information is saved on the database as well as their highest level achieved 3b. The player's username is not unique and must be changed | 4. The player can log in to their account and view their high score |

| Postconditions: The player's username, password, and high score is saved in the database and the game is returned to the main menu |
|------------------------------------------------------------------------------------------------------------------------------------|


## Requirement Usecase Traceability Matrix Table

| Functional Requirement | Usescases |
| :---- | :---- |
| FR1 | UC3, UC4, UC6 |
| FR2 | UC6 |
| FR3 | UC2, UC6 |
| FR4 | UC2, UC4 |
| FR5 | UC7 |
| FR6 | UC5 |
| FR7 | UC6 |
| FR8 | UC3, UC4, UC6 |
| FR9 | UC8 |
| FR10 | UC8 |