## MiddleWare
Middleware intercept all 'message' sent by client. Don't abuse it to keep better performance.

#### server.use  
use method get a function with four parameters  
* evt : the event name called by client to server
* socket : the client socket
* data : a data array sent by client
* next : method to iterate next middleware

```javascript
const logMethod = (evt, socket, data, next)=>{
  console.log('--------Client Method Log--------')
  console.log('Evt called => %s', evt)
  console.log('Client ID  => %s', socket.uuid)
  console.log('Data List  => %s', data)
  next()
}

server.use(logMethod);
```