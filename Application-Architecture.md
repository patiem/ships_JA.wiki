**Game architecture**  
  
This project has been built basing on the client-server architecture: 
  
![](Client-server-model.png)  

It comprises 3 modules:  
- client
- server 
- utils  

Client - represents the front-end part  
  
Server - represents the back-end part  
  
Utils - provides tools used by both the client and the server e.g. JSON parser  
        
It uses Socket objects as a representation of connection endpoints.  
The game's server hinges on the single-thread architecture.  
Once started, server starts listening on a fixed port number (5000 per default).  
When a player initiates a connection, it is automatically added to the player queue which is responsible for switching active players.  
Players are allowed to deploy their ships by dragging the squares to the desired fields.
JSON format is used for sending data on the selected fleet from GUI to server. 
Only the active player is allowed to fire, the other player's board is supposed to go grey until his/her turn comes (not yet fully implemented).  
The game has a basic state machine implementation used e.g. for sending shot results to the GUI.
After every shot the list containing one of the player's fleet is checked to find out if his/her ship has been hit.  
If the number of hits matches the entire fleet size, the game moves to the win state and the players are informed accordingly.



