# important file :
client protocole emit : socketIO.js

server protocole emit : index.ts(tmp)

# Game Object Protocol

## OBJECT PROTOCOL

### USER
```ts
interface IUser {
    name: string;
    room: string;
    uuid: string;
    isAlive ?: boolean;
}
```

### USER LIST
```ts
class UserList {
rooms : User[]; // implement IUserInterface
}
```

### ROOM
```ts
enum ERoomState {
  WAIT_USER = 'WAIT_USER',
  RUNING_GAME = 'RUNING_GAME',
  END_GAME = 'END_GAME',
}

### ROOMLIST
```ts
class RoomList {
rooms : Room[];
}
```

### TETRIMINOS
```ts
// shape : store all rotation for a tetriminos
// color ; color of this shape // useless
interface ITetriminos {
    shape : number[][][],
    color : string
}
```

```ts
interface IRoom {
  name: string;
  uuid: string;
  userList: string[];
  owner: string;
  state: ERoomState;
}
```
### GLOBAL
store user and room
```ts
interface IGlobal {
  users: UserList;
  rooms: RoomList;
}
```
## LOGIN
```ts
client : SOCKET_SEND_USERNAME username : string
server:
// confirm user creation
SOCKET_RECV_USERNAME, {username ; string, error : boolean errorMsg : string};

// Send all rooms and all user to the client
SOCKET_ALL_ROOMS {users : IUsers[] , rooms : IRooms[]};

// Client
// save users and rooms inside a reducer
```
## JOIN ROOM
```
client :  SOCKET_JOIN_ROOM roomname : string
server:
// send to all client the new room
SOCKET_NEW_ROOM room : IRoom

// send to client - current room
SOCKET_CONFIRM_JOIN_ROOM room : IRoom

// client - pour le moment on va dupliquer les rooms
receive : 
SOCKET_NEW_ROOM : patch list room
SOCKET_CONFIRM_JOIN_ROOM : set roomdata

```
## SOCKET_GET_NEXT_TETRIMINOS
### current version
```ts
client:
SOCKET_GET_NEXT_TETRIMINOS
server : 
SOCKET_GET_NEXT_TETRIMINOS tetriminos : ITetri

### future version : 
send only id of a tetriminos
```

## SOCKET RUN GAME
```
client : SOCKET_RUN_GAME roomName : string 
server receive : 
// owner check update room
// all user connect
SOCKET_UPDATE_ROOM : {room : IRoom, error : false, errorMsg : ''}

// send 2 tetriminos of our current player
SOCKET_GET_NEXT_TETRIMINOS {tetris : ITetriminos[], err : false, errMsg : ''}

```

## SOCKET USER DAD
goal : when an user die we save it on server and send back to the client

### SOCKET_UPDATE_TETRI_BOARD
server send SOCKET_UPDATE_TETRI_BOARD
we update user.saveTetriBoard
server send :
broadcast on all other user with the new shadow: SOCKET_UPDATE_TETRI_BOARD

# todo

### SOCKET_LEAVE_ROOM
client send : SOCKET_LEAVE_ROOM // unsubscribe an user on a current room 
// remove it from the object and send SOCKET_PATCH_ROOM with the new room
// clear user saveTetriminos and patch the user


### SOCKET_NEW_GAME
