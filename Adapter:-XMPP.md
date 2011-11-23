If you want Hubot to reside in your XMPP MUC chatroom, this adapter would be useful.

For hubot 2.0, you can get the xmpp connector by using the `hubot-xmpp` package in npm.  This package is also available at http://github.com/markstory/hubot-xmpp.

## Setting Up Environment Variables

The XMPP adapter requires only 3 (5 if you need specify server and port) environment variables to be set to able to use it.

* `HUBOT_XMPP_USERNAME`
* `HUBOT_XMPP_PASSWORD`
* `HUBOT_XMPP_ROOMS`

Optional:

* `HUBOT_XMPP_HOST`
* `HUBOT_XMPP_PORT`

### Setting Config Variables on Heroku

To set these variables on a Hubot deployed to Heroku you can use the following command from the directory of your deployed Hubot.

```
heroku config:add HUBOT_XMPP_USERNAME="example@jabber.org" HUBOT_XMPP_PASSWORD="HUBOT_XMPP_PASSWORD" HUBOT_XMPP_ROOMS="room@conf.jabber.org"
```

#### Chatroom with password

Please use `jid:passwd` syntax.

```
HUBOT_XMPP_ROOMS="room@conf.jabber.org:p4sw0rd" # example
```

#### Multiple chatrooms

Please use `jid1,jid2` syntax.

```
HUBOT_XMPP_ROOMS="room1@conf.jabber.org,room2@conf.jabber.org" # example
```

#### Miltiple chatrooms with password

```
HUBOT_XMPP_ROOMS="room1@conf.jabber.org:p4sw0rd,room2@conf.jabber.org:r4nd0m" # example
```

**Warning: password can not contain comma.**

### Setting Config Variables Elsewhere

To set these variables on a Hubot deployed to a UNIX(-like) operating system you can use the following commands.

```
export HUBOT_XMPP_USERNAME="example@jabber.org"
export HUBOT_XMPP_PASSWORD="account password"
export HUBOT_XMPP_ROOMS="room@conf.jabber.org"
```