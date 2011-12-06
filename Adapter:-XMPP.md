XMPP is the protocol used by [Jabber](http://www.jabber.org/).

You should report any issues or submit any pull requests to the
[XMPP adapter](https://github.com/markstory/hubot-xmpp) repository.

## Getting Started

You will also need to edit the `package.json` for your hubot and add the
`hubot-xmpp` adapter dependency.

    "dependencies": {
      "hubot-xmpp": ">= 0.0.4",
      "hubot": ">= 2.0.0",
      ...
    }

Then save the file, and commit the changes to your hubot's git repository.

If deploying to Heroku you will need to edit the `Procfile` and change the
`-a campfire` option to `-a xmpp`. Or if you're deploying locally
you will need to use `-a xmpp` when running your hubot.

## Configuring the Adapter

The XMPP adapter requires only the following environment variables.

* `HUBOT_XMPP_USERNAME`
* `HUBOT_XMPP_PASSWORD`
* `HUBOT_XMPP_ROOMS`

And the following are optional.

* `HUBOT_XMPP_HOST`
* `HUBOT_XMPP_PORT`

### XMPP Username

This is the username of the Jabber account your hubot will login with. Make a
note of it.

### XMPP Password

This is the password of the Jabber account your hubot will login with. Make a
note of it.

### XMPP Rooms

This is a comma separated list of JIDs for the rooms you want your hubot to
join. You can use the format `jid:password` if you require a password for the
room. You cannot use passwords with `,` in them. Make a note of the rooms you
want.

### XMPP Host

This is the optional hostname of the Jabber server you want to connect to. Make
a note if you require it.

### XMPP Port

This is the optional port of the Jabber server you want to connect to. Make a
note if you require it.

### Configuring the variables on Heroku

    % heroku config:add HUBOT_XMPP_USERNAME="..."

    % heroku config:add HUBOT_XMPP_PASSWORD="..."

    % heroku config:add HUBOT_XMPP_ROOMS="...,..."

Optional

    % heroku config:add HUBOT_XMPP_HOST="..."

    % heroku config:add HUBOT_XMPP_PORT="..."

### Configuring the variables on UNIX

    % export HUBOT_XMPP_USERNAME="..."

    % export  HUBOT_XMPP_PASSWORD="..."

    % export HUBOT_XMPP_ROOMS="...,..."

Optional

    % export HUBOT_XMPP_HOST="..."

    % export HUBOT_XMPP_PORT="..."

### Configuring the variables on Windows

Coming soon!
