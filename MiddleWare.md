## MiddleWare
Only available in develop branch. 
This system is not completly release. System can't cancel request.

How to use :  


#### server.use  
use method get a function with four parameters  
* evt : the event name called by client to server
* socket : the client socket
* data : a data array sent by client
* next : method to iterate next middleware

```javascript
server.use((evt, socket, data, next)=>{
if(evt === 'join'){
console.log('ok client attempt to join room');
}
next();
});
```