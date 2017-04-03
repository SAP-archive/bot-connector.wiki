## Set up your Facebook page

Start by [creating your page](https://www.facebook.com/pages/create/?ref_type=logout_gear).

 [facebook]: https://raw.githubusercontent.com/RecastAI/bot-messenger/master/ressources/S%C3%A9lection_021.png "Creating you page"
![alt text][facebook]

* Choose the category of your page
* Fill out the Facebook requirements step by step

[facebook-set-up]: https://raw.githubusercontent.com/RecastAI/bot-messenger/master/ressources/S%C3%A9lection_022.png "Steup of your page"
![alt text][facebook-set-up]

## Set up your Facebook account

* Log on to your Facebook Developers account
* Create a new Facebook app

[facebook-first]: https://raw.githubusercontent.com/RecastAI/bot-messenger/master/ressources/S%C3%A9lection_028.png "first page"
![alt text][facebook-first]

* Get your app secret and ID from the [Dashboard](https://developers.facebook.com/apps/258158857911674/dashboard/)

[facebook-app]: https://raw.githubusercontent.com/RecastAI/bot-messenger/master/ressources/S%C3%A9lection_025.png  "Creating you page"

![alt text][facebook-app]

* Get your page Token on [Messenger](https://developers.facebook.com/apps/258158857911674/messenger/).

[facebook-pageToken]: https://raw.githubusercontent.com/RecastAI/bot-messenger/master/ressources/S%C3%A9lection_026.png "Creating you page"

![alt text][facebook-pageToken]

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

#### Ngrok

* Download the appropriate version of [Ngrok](https://ngrok.com/download).
* Open a new tab in your terminal:
```
./ngrok http 8080
```
* Copy past the ``` https://*******ngrok.io``` you get, you will need it for the next step.
* Leave your Ngrok serveur running.

#### Config webhook

* go back to the Facebook Developer page and add a new webhook.

[webhook]: https://raw.githubusercontent.com/RecastAI/bot-connector/master/resources/messenger/messenger.jpg "Webhook page"
![alt text][webhook]

* Subscribe your page to the webhook you just created.
* Your token is the slug of your bot.

[suscribe]: https://raw.githubusercontent.com/RecastAI/bot-messenger/master/ressources/S%C3%A9lection_024.png "Subscribe page"

![alt text][suscribe]

## Your bot

* A small bot example:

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