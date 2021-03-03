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
```ts
interface IGlobal {
  users: UserList;
  rooms: RoomList;
}
```
## LOGIN
```
client : SOCKET_SEND_USERNAME username
server:
send all rooms
send all users
```
## JOIN ROOM
```
if unknown room:
* create it
* add new room on the server
* set owner
* server send new room to the client : SOCKET_NEW_ROOM
* server send confimation on new room data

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