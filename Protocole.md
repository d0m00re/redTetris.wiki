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

## JOIN ROOM

## 
