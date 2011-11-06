## Extra Dependencies

The Twitter adapter requires oauth so before using install oauth with `npm install oauth`

## Setting Up Environment Variables

The Twitter adapter needs access to a Twitter application. You can create one at https://dev.twitter.com. After the application has been created you can get your consumer key consumer secret. You can also have Twitter generate access token and access token secret to access the app as the user you created the app under. Finally you need to let your give your app read and write permissions so Hubot can reply to you. You can do this under the settings tab under Application Type.

The environment variables needed are:

 * `HUBOT_TWITTER_KEY`
 * `HUBOT_TWITTER_SECRET`
 * `HUBOT_TWITTER_TOKEN`
 * `HUBOT_TWITTER_TOKEN_SECRET`

### Setting Config Variables on Heroku

To set these variables on a Hubot deployed to Heroku you can use the following command from the directory of your deployed Hubot.

```
heroku config:add HUBOT_TWITTER_KEY="key" HUBOT_TWITTER_SECRET="secret" HUBOT_TWITTER_TOKEN="token" HUBOT_TWITTER_TOKEN_SECRET="secret"
```

### Setting Config Variables Elsewhere

To set these variables on a Hubot deployed to a UNIX(-like) operating system you can use the following commands. This can also be placed in ~/.bashrc or /etc/bashrc

```
export HUBOT_TWITTER_KEY="key"
export HUBOT_TWITTER_SECRET="secret"
export HUBOT_TWITTER_TOKEN="token"
export HUBOT_TWITTER_TOKEN_SECRET="secret"
```