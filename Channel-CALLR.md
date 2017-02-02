## Set up your CALLR account


* Sign up on the CALLR website with either your Linkedin or your email account.
[Kik]: https://cdn.recast.ai/bot-connector/callrStep.png "Kik you page"
![alt text][Kik]
* The CALLR service will then provide you with the user name and password which you'll need to use its service.

## Start your bot in local

### Ngrok

* Download the appropriate version of Ngrok on your computer
* Open a new tab in your terminal:

```
./ngrok http 8080
```

* Copy and paste the https://*******ngrok.io you get, you will need it for the next step
* Leave your Ngrok serveur running*



## Start Connector in local

* Clone and install Connector
```bash
$ git clone https://github.com/RecastAI/bot-connector.git
$ cd bot-connector
$ yarn install
$ yarn start-dev
```

* Create your bot
```bash
$ curl -X POST "http://localhost:8080/bots/" --data "url=Bot_url"
```

* Create your channel
```bash
$ curl -X  POST \
  --data "slug=YOUR_CHANNEL_SLUG" --data "isActivated=true" --data "type=callr" \
  --data "password=YOUR_CALLR_PASSWORD" --data "webhook=YOUR_NGROK_URL" --data "userName=YOUR_CALLR_USERNAME" \
  "http://localhost:8080/bots/:bot_id/channels"
```


## Your bot

A small example of bot:
```javascript
 import express from 'express'
 import bodyParser from 'body-parser'
 import request from 'superagent'
 
 const app = express()
 app.set('port', process.env.PORT || 5000)
 app.use(bodyParser.json())
 
 const config = { url: 'http://localhost:8080', botId: 'yourBotId' }
 
   /* Get the request from the connector */
 
   app.post('/', (req, res) => {
     const conversationId = req.body.message.conversation
       const messages = [{
         type: 'text',
         content: 'my first message',
       }]
 
     /* Send the message back to the connector */
     request.post(`${config.url}/bots/${config.botId}/conversations/${conversationId}/messages`)
       .send({ messages, senderId: req.body.senderId })
       .end((err, res) => {
         if (err) {
           console.log(err)
         } else {
           console.log(res)
         }
       })
   })
 
 app.listen(app.get('port'), () => {
   console.log('Our bot is running on port', app.get('port'))
 })
```