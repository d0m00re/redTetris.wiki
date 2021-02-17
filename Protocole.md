# Protocole

## OBJECT PROTOCOL

### USER
```ts
interface IUser {
  username: string;
  room: string;
  uuid: string;
}
```
### ROOM
```ts
enum ERoomState {
  WAIT_USER = 'WAIT_USER',
  RUNING_GAME = 'RUNING_GAME',
  END_GAME = 'END_GAME',
}

interface IRoom {
  name: string;
  uuid: string;
  userList : IUser[];
  owner : IUser;
  state : ERoomState;
}
```
### global
```ts
interface IGlobal {
  users: IUser[];
  rooms: IRoom[];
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