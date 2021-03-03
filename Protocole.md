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
### global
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
client:
SOCKET_GET_NEXT_TETRIMINOS
server : 
SOCKET_GET_NEXT_TETRIMINOS tetriminos : ITetri

### future version : 
send only id of a tetriminos

```
if unknown room:
* create it
* add new room on the server
* set owner
* server send new room to the client : SOCKET_NEW_ROOM
* server send confirmation on new room data

* save current room on client : SET_ROOM
SET_ROOM take room object

```

```
client : SOCKET_JOIN_ROOM roomname:string
server:
SOCKET_NEW_ROOM : send new room to all client
SOCKET_CONFIRM_JOIN_ROOM : confirmation data
```
## GET TETRIMINOS
return a tetriminos from the server.
```
{
tetri,
err,
errMsg
} 

{
export interface ITetriminos {
    shape : TTetri,
    color : string
}
}
```