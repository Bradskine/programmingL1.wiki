# Variables constants and arrays

##  Variables                      
       player variables
        var playerWidth = 70;
        var playerHeight = 70;
        var playerXpos = 160;
        var playerYpos = 600;
        var up = true;
        playerSpeed varialbes
        var playerYspeed = 0;
        var playerMaxSpeed = -8;
         grabity vars 
        var gravityStrength = 0;
        var gravityChangeSpeed = 0.5;
        Obstacle variables
        var lasers = [];
        var laserCount = 0;
        var laserMaxCount = 1;
        var laserXspeed = 0;
        var minGap = 0;
        var maxGap = 500;
        var SpaceBarPressed = false;
        var score = 1;
        //PowerUP/gravitysuit
        var powerUps = [];
        var powerUpActive = false;
        //game over
        var gameOverScreen = new Image();
        var gameFinished = false;
        var name = prompt("What's your name")
       
   ## Constants
       const playerAcceleration = -0.5;
       const gravityMaxSpeed = 8;
       const floor = 600;
       const ceiling = 50;
       const GRAVITYSUITWIDTH = 50;
       const GRAVITYSUITHEIGHT = 50;
       const SPACEBAR = 32;
       const UPARROW = 38;
Functions
drawplayer