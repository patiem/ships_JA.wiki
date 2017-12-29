**Game architecture**  
  
This project has been built basing on the client-server architecture: 
  
![](Client-server-model.png)  
  
It uses the Socket objects as a representation of connection endpoints.  
The server hinges on the single-thread architecture.  
Once started, the server starts listening on a fixed port number (5000 per default).  
When a player initiates a connection, it is automatically added to the player queue which is responsible for switching active players.  
Only the active player is allowed to fire, the other player's board is supposed to go grey until his/her turn comes (not yet fully implemented).  
The game has a basic state machine implementation used e.g. for sending shot results to the GUI.


