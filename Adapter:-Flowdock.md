# Adapter: Flowdock

## Requirements

* [Flowdock adapter](https://github.com/flowdock/hubot-flowdock.git "Flowdock adapter for Hubot")

## Follow the common installation instructions
See [Hubot on Heroku](https://github.com/github/hubot/wiki/Hubot-on-Heroku).

Before proceeding to steps regarding heroku, you need to add the hubot-flowdock adapter as a npm dependency for your deployable hubot.

    # somewhere in package.json:
      "dependencies": {
        "hubot-flowdock": "0.1",
        "hubot": "2.0",
        ...
       }

## Setting Up Environment Variables
The Flowdock adapter requires only 2 environment variables to be set to able to use it.

* `HUBOT_FLOWDOCK_LOGIN_EMAIL`
* `HUBOT_FLOWDOCK_LOGIN_PASSWORD`

## Deploy on Heroku
* `heroku create --stack cedar`
* ( Start hubot with `-a flowdock`, so for Heroku, Procfile becomes `app: bin/hubot -a flowdock` - commit the file)
* `git push heroku master`
* `heroku config:add HUBOT_FLOWDOCK_LOGIN_EMAIL="email@somewhere"`
* `heroku config:add HUBOT_FLOWDOCK_LOGIN_PASSWORD="password"`
* `heroku addons:add redistogo:nano`
* `heroku ps:scale app=1`

## Deploy Elsewhere
* `export HUBOT_FLOWDOCK_LOGIN_EMAIL="email@somewhere"`
* `export HUBOT_FLOWDOCK_LOGIN_PASSWORD="password"`
