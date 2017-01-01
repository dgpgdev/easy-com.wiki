## Room System
Easy-Com is build with a simple room system. You can use the room manager or socket to interact with room.

#### server.roomManager
Get the room manager instance. You can manipulate room.
```javascript
server.roomManager;
```
#### roomManager.create(roomID, keepAlive = false)
By default all room are temporary. If no clients are inside when a leave method is called the room manager remove it.
*this example create a room identified by 'myroom' and permanently*
```javascript
server.roomManager.create('myroom', true);
```

#### roomManager.getRoom(roomID)
return a room object identified by roomID
```javascript
server.roomManager.getRoom('myroom');
```

#### room.getRooms()
return an array who contains all room created on server.
```javascript
server.roomManager.getRooms();
```