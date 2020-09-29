# Project Technical Specifications

This project is based on microservices and Docker containers and uses Angular 9 framework.

## Backend
 - Microservice architecture
 - .NET Core 3.1
 - Docker
 - Swagger
 - Each microservice is in it's own container 
 - Additional container for MSSQL
 - Signal R
#### Services
- ##### Chat
     Simple microservice for exchanging messages between users, implemented with Signal R.
    - ```Join(string user, string groupName)```
       first method that client should invoke, joining group for chatting
    - ```SendMessage(ChatMessage message, string groupName)``` 
       sending message to group of people
    - ```SendPrivate(string fromUser, string message, string toUser)```
       send message to only one user
    - ```AddUser(string username)```
    - ```OnDisconnectedAsync(Exception exception)```
- ##### Game 
     Microservice for exchanging signals during the game.
    - ```Join(string playerName, string groupName, string gameName)```
      first method that client should invoke, joining game
    - ```PlayXOMove(XOMove move, string groupName)```
      send move for Tic-Tac-Toe that has been played
    - ```PlayHangmanMove(HangmanMove move, string groupName)```
      end move for Hangman that has been played
    - ```OnDisconnectedAsync(Exception exception)```
- ##### Identity
  Microservice for registration, logging and authentication of users.
  - JWT used for tokens
  - bcrypt used for encryption of passwords
  - DTO used
- ##### RoomService
  Microservice for room making. Signal exchange within the room implemented with Signal R. 
    - ```JoinRoom(string roomName)```
    joining room with roomName
    - ```LeaveRoom(string roomName)```
    leaving room with roomName
    - ```FullRoom(Room room)```
    signals that room is full
    - ```RoomMade(Room room)```
    signals that room is made
    - ```RoomUpdated(Room room)```
    signals that room is updated
    - ```RoomClosed()```
    signals that room is closed


## Frontend
- Angular 9.1 framework
- Angular Material UI component library
- Signal R
 
##### Services
 - AuthService 
    - ```singIn(user)```
      http POST user to https://localhost:5430/api/Users/login
    - ```singUp(user)```
      http POST user to https://localhost:5430/api/Users/register  
     
     user: {username: string, password: string}
 - ChatService
    - ```startConnection(username, roomId)``` 
    start signalR connection on https://localhost:5431/chathub  
    - ```sendMessage(messageContent, username, roomId)```
    sends message using hubConnection   
    message: { user: string, message: string }
 - RoomService
    - ```getRooms()```
    returns all room data    
    Room: {id: number, gameId: number, participants: Participant[]}   
    Participant {id: number, name: string}
    - ```startConnection(username)```
    start signalR connection on https://localhost:5432/roomhub
    setting actions on  
    *FullRoom, RoomMade, RoomUpdated, RoomClosed*
    - ```getTicTacToeRooms()```
    filter rooms for TicTacToe from all rooms
    - ```getHangmanRooms()```
    filter rooms for Hangman from all rooms
    - ```joinRoom (room, username)```
    adding user in room 
    - ```createRoom(gameName, username)```
    creating new room for matching game with user inside 
    - ```closeRoom()```  
##### Components
- ##### SignIn component
  Material dialog with username and password fields.
- ##### SignUp component
  Material dialog with username and password fields.
- ##### NotSignedin component
  Material dialog with message that informs user he isn't signed in.
- ##### Sidebar component
  Sidebar that menages signing in, signing up, signing out and closing room, and also containers chat when user is in a room.
- ##### Games component
  Shows pictures for games that can be played. 
  Opens JoinRoom dialog when clicked on game picture. 
  Opens NotSignedin dialog when clicked on game picture if user is not logged in.
  Shows progress bar while waiting for other participants so that game can start.
- ##### JoinRoomDialog component 
  Material dialog that lists all available rooms for selected game and offers creating room when there are no available rooms.
- ##### Chat component 
  Implements sending messages in room.
- ##### TicTacToe component
  Implements playing TicTacToe game.
- ##### Hangman component
  Implements playing Hangman game.
