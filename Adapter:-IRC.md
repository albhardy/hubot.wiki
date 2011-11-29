## Requirements

For hubot 2.0, you can get the irc connector by using the `hubot-irc` package in npm.  This package is also available at [hubot-irc](https://github.com/nandub/hubot-irc "IRC adapter for Hubot")

## Setting Up Environment Variables

The IRC adapter requires a few environment variables to be set to able to use it.

* `HUBOT_IRC_NICK`
* `HUBOT_IRC_ROOMS`
* `HUBOT_IRC_SERVER`

Optional:

* `HUBOT_IRC_PORT`
* `HUBOT_IRC_PASSWORD`
* `HUBOT_IRC_NICKSERVE_PASSWORD`
* `HUBOT_IRC_SERVER_FAKE_SSL?`
* `HUBOT_IRC_UNFLOOD?`
* `HUBOT_IRC_DEBUG?`
* `HUBOT_IRC_USESSL?`

### Setting Config Variables on Heroku

To set these variables on a Hubot deployed to Heroku you can use the following command from the directory of your deployed Hubot.

```
heroku config:add HUBOT_IRC_NICK="hubot" HUBOT_IRC_ROOMS="#hubot" HUBOT_IRC_SERVER="irc.freenode.net"
```

#### Multiple chatrooms

Please use `#channel1,#channel2` syntax.

```
HUBOT_IRC_ROOMS="#hubot,#hubot-irc" # example
```

### Setting Config Variables Elsewhere

To set these variables on a Hubot deployed to a UNIX(-like) operating system you can use the following commands.

```
export HUBOT_IRC_NICK="hubot"
export HUBOT_IRC_ROOMS="#hubot"
export HUBOT_IRC_SERVER="irc.freenode.net"
```