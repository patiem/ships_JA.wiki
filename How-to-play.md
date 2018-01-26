In order to launch the game, please download the cloneRepo.sh script.
Launch this script providing as argument the folder name where you wish the project to be placed.
Once cloning is finished, navigate to the provided folder.
All the remaining scripts are supposed to be launched while in the '/scripts' folder of the cloned project.

### If you wish to start only the server:
1. Run script 0_launchServer.sh . 
2. If you want to have the transcript saved in a file, run the above script with the argument 'file'. 
For the graphical transcript option  the argument is 'graphical'.

### If you wish to only start the client:
1. Run script 0_launchClient.sh with the server IP address as the first argument (or 'localhost' for localhost). 
2. In order to change the language (default is English) provide 'Polish' as the second argument.

### If you want to start the server together with one of the clients:

1. Run 1_setupClientAndServer.sh script to launch the server and one client on the same machine.
If you wish to change the default arguments run the aforementioned script with the following arguments: 'file' or 'graphical' and 'Polish' or 'English'.
For example: *./1_setupClientAndServer.sh file English*

### If you want to start the server alongside both of the clients on the same machine:

1. Refer to *"If you want start server and one client on your computer"*
2. Refer go to *"If you want start only client on your computer"*

   
Upon launching the game , you will see the below screen:
  
![](nameScreen.png)  
  
   
   

Please provide your name and then click 'Next'.  
Then, the following screen will appear:  
  
  
![](fleetInputScreen.png ) 
   
  
This allows you to deploy your fleet on the board.  
Please bear in mind that you have to deploy all of the available ships.
  
You are not allowed to place your ships on fields directly adjacent to those already taken by a different one.  
Such fields will be marked in grey as presented below:  
  
 ![](dragFleet.png)  
  

When you finish deploying your fleet, please click the 'Play' button to start the game.  
However, before you start firing at you opponent's fleet, you will need to wait for him/her to do the same.


![](waitForSecondPlayer.png)  
  
  

  
  
Once your opponent has joined the game, the fun part begins. All you have to do is fire at your adversary's fleet.  
Successful shots will be marked in red as presented below:  
  
  

  ![](HitShot.png)
  
  
When you miss, the field you fired at goes blue:  
  
  
![](MissedShot.png)  
  
 
When a ship is sunk its masts go red and the adjacent fields go blue as no other ship is placed there.  
  
  
  
![](SunkShip.png)  
  


On the right-hand side you can see the current state of your fleet with the hit masts marked in dark red.
If all of your opponent's ships have been destroyed, you will see the appropriate message, as below:  
  
![](youWonScreen.png)  
  
  
The other player will see the below screen:  
  
  
![](Lost.png)  
  

  
Enjoy the game !
  
  






