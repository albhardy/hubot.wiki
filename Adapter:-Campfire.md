[Campfire](http://campfirenow.com) is the web based chat application built by [37 Signals](http://37signals.com). The Campfire adapter is one of the original adapters in Hubot.

## Getting Started

First you will need a Campfire account, you can sign up for [a free account](https://signup.37signals.com/campfire/free/signup/new).

Next you will need to create an account on Campfire for your Hubot and allow it to connect to your rooms.

Sign into Campfire with your Hubot's account and click the **My Info** link in the top right. Note down the API token which you will see in a rounded rectangle on the page. Now you need to grab the room IDs of your rooms you want your Hubot to join. From **The Lobby** you can join the rooms and get the room ID which is the number at the end of the URL. Also note down these IDs for later.

## Setting Up Environment Variables

The Campfire adapter requires only 3 environment variables to be set to able to use it.

* `HUBOT_CAMPFIRE_ACCOUNT`
* `HUBOT_CAMPFIRE_TOKEN`
* `HUBOT_CAMPFIRE_ROOMS`

### Setting Config Variables on Heroku

To set these variables on a Hubot deployed to Heroku you can use the following command from the directory of your deployed Hubot.

```
heroku config:add HUBOT_CAMPFIRE_ACCOUNT="your account subdomain" HUBOT_CAMPFIRE_TOKEN="the api token noted down" HUBOT_CAMPFIRE_ROOMS="your,room,ids,sep,by,commas"
```

### Setting Config Variables Elsewhere

To set these variables on a Hubot deployed to a UNIX(-like) operating system you can use the following commands.

```
export HUBOT_CAMPFIRE_ACCOUNT="your account subdomain"
export HUBOT_CAMPFIRE_TOKEN="the api token noted down"
export HUBOT_CAMPFIRE_ROOMS="your,room,ids,sep,by,commas"
```