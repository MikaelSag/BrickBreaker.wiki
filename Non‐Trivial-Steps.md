### UC1. Player starts a new game  
- **Step 2**: Game transitions to first level
  - **Object creation**: a new Level1 instance is created (subclass of World)
    - Initializes Paddle, Ball, and Brick objects
  - **Object associations**: Level1 is associated with the current game world instance
  - **Object modifications**:
    - The Ball is attached to the Paddle (ball.setLocation(paddle.getX(), paddle.getY() - offset))

---

### UC2. Player progresses through a level  
- **Step 2**: Game transitions to next level
  - Object creation: Next level object is created
  - Object association: New level is associated with the current game instance
  - Object modification: Game state is updated to "next level loaded"

- **Step 3**: Game initialized ball and paddle  
  - Object creation: Ball and paddle objects are created
  - Object association: Ball and paddle are associated with Level1
  - Object modification: Ball and paddle position and velocity are modified to be at the starting values

---

### UC3. Player hits the ball with the paddle
- **Step 2**: The ball bounces off the paddle
  - **Object creation & interaction**: Ball and Paddle  
    - Ball detects collision with Paddle 
    - Ball calculates and updates direction it goes towards 
  - **Object modifications**:  
    - Ball’s velocity and direction are updated to reflect the bounce  

---

### UC4. Player misses the ball
- **Step 2**: The ball falls past the paddle and goes out of bounds
  - **Object creation & interaction**: Ball and Game State  
    - Ball goes past the paddle towards the lower boundary of the game; game detects out-of-bounds  
    - Game checks if player has remaining lives  
  - **Object associations**:  
    - If there are some lives left, Ball is reattached to the Paddle  
    - If no lives remain, the current world is switched to Game Over screen  
  - **Object modifications**:  
    - Lives counter is decremented in UI  
    - Ball is reset and stuck to Paddle  
    - Game mode is either reset for next attempt or ended

---

### UC5. Player begins a new game or level
- **Step 3**: The ball is unstuck from the paddle and begins moving vertically
  - **Object modifications**:  
    - Ball’s velocity is set to begin motion  

---

### UC6. Player breaks a brick
- **Step 2**: Game verifies if the brick should break (the entire step 2, 2a, 2b, 2bi, 2bii are non-trivial)
  - **Object creation & interaction**: Brick and Ball
    - Ball detects collision with a Brick using Greenfoot’s getOneIntersectingObject(Brick.class)
    - Brick class defines type (regular vs key brick) and durability (hit count for key brick)
  - **Object associations**:
    - World class must track brick count and keep track of whether KeyBrick is broken
  - **Object modifications**:
    - Regular Brick instances are broken once they're hit by the Ball
    - KeyBrick increments hit count, updates its visual state (to "cracked"), and is broken if hitCount == 3

---

### UC8. Player wants to save their progress
- **Step 2**: Game presents the player with text boxes to create a username and password
  - **Object creation & interaction**: Text fields, Submit button, Storage System  
    - Input boxes for username and password are displayed   
  - **Object associations**:  
    - Successful registration links username to save data (level, high score)  
    - Game stores reference to logged-in player profile  
  - **Object modifications**:  
    - If registration succeeds, username, password, and high score are stored
