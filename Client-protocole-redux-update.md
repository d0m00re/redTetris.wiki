# describe redux management when we receive a socket

# SOCKET USER DEAD
```
when reach isLoose function === true
emit SOCKET_USER_DEAD
receive new user update
update |  patchUser user
```