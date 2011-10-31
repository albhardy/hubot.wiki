# Flowdock

## Setting Up Environment Variables
The Flowdock adapter requires only 2 environment variables to be set to able to use it.

* `HUBOT_FLOWDOCK_EMAIL`
* `HUBOT_FLOWDOCK_PASSWORD`

## Deploy on Heroku
* `heroku create --stack cedar`
* ( Start hubit with `-a flowdock`, so for Heroku, Procfile becomes `app: bin/hubot -a flowdock` - commit the file)
* `git push heroku master`
* `heroku config:add HUBOT_FLOWDOCK_LOGIN_EMAIL="email@somewhere"`
* `heroku config:add HUBOT_FLOWDOCK_LOGIN_PASSWORD="password"`
* `heroku addons:add redistogo:nano`
* `heroku ps:scale app=1`

## Deploy Elsewhere
* `export HUBOT_FLOWDOCK_EMAIL="email@somewhere"`
* `export HUBOT_FLOWDOCK_PASSWORD="password"`
