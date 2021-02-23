# First Code
```js
const keepAlive = require('./alive.js');
````
# Second code
```js
keepAlive();
```
# alive.js file code
```js
const express = require('express');

const server = express();

server.all('/', (req, res)=>{
    res.send('Your bot is alive!')
})

function keepAlive(){
    server.listen(3000, ()=>{console.log("Server is Ready!")});
}

module.exports = keepAlive;
```