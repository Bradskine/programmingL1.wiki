# Variables constants and arrays

##  Variables                      
        player variables
        playerWidth = 70;
        playerHeight = 70;
        playerXpos = 160;
        playerYpos = 600;
        up = true;
        playerSpeed varialbes
        playerYspeed = 0;
        playerMaxSpeed = -8;
         grabity vars 
        gravityStrength = 0;
        gravityChangeSpeed = 0.5;
        Obstacle variables
        laserCount = 0;
        laserMaxCount = 1;
        laserXspeed = 0;
        minGap = 0;
         maxGap = 500;
        SpaceBarPressed = false;
        score = 1;
        //PowerUP/gravitysuit
        powerUpActive = false;
        //game over
        gameOverScreen = new Image();
        gameFinished = false;
        name = prompt("What's your name")
        playerAcceleration = -0.5;
       gravityMaxSpeed = 8;
       floor = 600;
       ceiling = 50;
##            Constants
        ///not many as many of my variables change once
      when the start position function is called
       GRAVITYSUITWIDTH = 50;
       GRAVITYSUITHEIGHT = 50;
       SPACEBAR = 32;
       UPARROW = 38;
  ##     Functions
     //mainloop   runs 60 times a second running the game
           //gameFinished == false then all the funcions in 
          the main loop run 
           //gameFinished == true then the functions stop and 
        the game over screen comes up
           //window.onload  
           // draws canvas and activates startpos
                                        //startpos sets 
              variables to what they start at pressing r 
               resets game by calling startPos
                            
     drawPlayer
          //draws the player
     PlayerMove
       if(powerUpActive == false) then
            // if jump key(UPARROW or WKEY pressed player 
            travels up and if jump keyreleased player travels 
         down
       if(powerUPActive == true) then
            if jump key released gravity flips and the player 
            either travels up unless touching CELING OR down 
            unless touching floor

     drawLasers 
        //forEach loop through lasers array and draw using colorRect function
     laserMove
        //forEach loop through lasers array moving lasers by changing x pos
      randLaser
         //gets all laser variables
         //create laser object that holds variables
         //push laser object into lasers array
     drawScore
         //draws the score when game is running at stops when gameFinished == true
     drawPowerUp
        //draws the powerUps with chance of spawing every 300 score
     powerUpMove
        //uses forEach to make powerUps move
     randPowerUp
        //randomizes power-up Ypos
  ##  Events
     keyPressed(evt)
        //checks if WKEY or UPARROW are being pressed and makes jumpKeyPressed
     keyReleased(evt)
         //makes jumpKeyPressed = false 
         //if spaceBarPressed shoots

        colorRect(  x,   y,   w,    h,     c)
             source,Xpos,Ypos,Width,Height,Color
     drawImg(src,   x,   y,   w,    h)
     gameOver
  ## Arrays  
     //powerUps (should not have been array as there is rarely if not ever
      more than one on the screen at the same time)
     lasers (hold multiple objects for laser info)
     scientist (hold multiple objects for laser info)
     
   ## Objects
     Laser variables   
        laserXpos,laserYpos,laserWidth,
        laserHeight,laserXspeeed
     scientist variables
         siXpos, siYpos, siSpeed
      const siHeight, siWidth

    powerUP variables
         puXpos, puYpos, puSpeed
        const siHeight, siWidth
    bullet variables
    //  bulletYpos, bulletXpos, bulletSpeed
      const bullet height, bulletWidth
     
