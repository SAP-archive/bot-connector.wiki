## Set up your Kik account

* Log into Kik on your phone
* Follow the steps on the Kik app to create your account
* Go on this page https://dev.kik.com/#/home to find the code you need to scan to have access to your bot
* Go to "Setting" > "Your Kik code" on your phone and use the picture icon to scan the code of your browser.
* Go on the Configuration page and copy your API Key

[Kik]: https://raw.githubusercontent.com/RecastAI/bot-connector/master/resources/kik/kik.png "Kik you page"
![alt text][Kik]

## Start your bot in local

#### Ngrok

* Download the appropriate version of [Ngrok](https://ngrok.com/download) on your computer
* Open a new tab in your terminal:
```
./ngrok http 8080
```
* Copy and paste the ``` https://*******ngrok.io``` you get, you will need it for the next step
* Leave your Ngrok serveur running

## Start Connector in local

* Clone and install Connector
```bash
$ git clone https://github.com/RecastAI/bot-connector.git
$ cd bot-connector
$ yarn install
$ yarn start-dev
```

* Create your connector
```bash
$ curl -X POST "http://localhost:8080/connectors/" --data "url=connector_url"
```

* Create your channel
```bash
$ curl -X  POST \
  --data "slug=YOUR_CHANNEL_SLUG" --data "isActivated=true" --data "type=kik" \
  --data "apiKey=YOUR_API_KEY" --data "webhook=YOUR_NGROK_URL" --data "userName=YOUR_BOT_NAME" \
  "http://localhost:8080/connectors/:connector_id/channels"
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
 
 const config = { url: 'http://localhost:8080', connectorId: 'yourConnectorId' }
 
   /* Get the request from the connector */
 
   app.post('/', (req, res) => {
     const conversationId = req.body.message.conversation
       const messages = [{
         type: 'text',
         content: 'my first message',
       }]
 
     /* Send the message back to the connector */
     request.post(`${config.url}/connectors/${config.connectorId}/conversations/${conversationId}/messages`)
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