## Before you start
### Node.js 12+ is required!
Make sure you have some understaning of **[Discord API](https://discordapp.com/developers/docs)**.

## API

### `Client` - main client class.  
Methods  
* `Auth(token)` - set up token for the client.  
* `Connect(resume, intents)` - connect the client to the gateway and start to receive intents. Args is optional.  
* `Disconnect()` - disconnect the client.  
* `Request(method, route, data)` - send a request to Discord API.  
* `WsSend(data)` - send data to the gateway directly.  

Events  
* `connect` - client established a connection to the gateway.
* `disconnect` - client disconnected.
* `packet` - intent packet received.
* `error` - some error happened.
* `warn` - other noticeable information.

### Other exports
`WebHost` - contains current Discord web address.  
`ApiHost` - contains current Discord API address.  
`CdnHost` - contains current Discord CDN address.  
`Routes` - base API route constructors.  
`Permissions` - list of known permissions.  
`Intents` - list of known intents.  

## Basic bot setup example
```js
const Discord = require('discordlite');

const client = new Discord.Client();

client.Auth('BOT_TOKEN');
client.Connect(false, Discord.Intents.GUILDS | Discord.Intents.GUILD_MESSAGES);

// Listen for intent packets
client.on('packet', packet => {
    // packet.t contains intent type
    // packet.d contains intent data
    if(packet.t == 'MESSAGE_CREATE')
        HandleMessage(packet.d);
});
```
You can read about possible intents [here](https://discordapp.com/developers/docs/topics/gateway#gateway-intents) and [here](https://discordapp.com/developers/docs/topics/gateway#commands-and-events-gateway-events).

## Scripting and routing
`Auth` and `Connect` functions are separated because API requests doesn't actually require connection to the gateway. This is useful if you want only a script that just sends some requests without actual client connection.
```js
const Discord = require('discordlite');

const client = new Discord.Client();

client.Auth('BOT_TOKEN');
// client.Connect() is not required if you don't need to listen intents

const Routes = Discord.Routes;
// Post a message in some channel
client.Request('POST', Routes.Channel('CHANNEL_ID') + '/messages', { content: 'Hello!' });
```
[Post message example in API.](https://discordapp.com/developers/docs/resources/channel#create-message)