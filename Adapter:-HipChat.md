## Getting Started

### Requirements

[HipChat adapter](https://github.com/hipchat/hubot-hipchat "HipChat adapter for Hubot"): `git clone https://github.com/hipchat/hubot-hipchat.git`

The HipChat adapter requires `node-stringprep` which, in turn, requires `icu-config` to be available in the path. If you're trying to play locally, then you need to install `icu4c`, which, conveniently, homebrew can take care of for you

    brew install icu4c

But brew will not link any of the utilities, you'll have to do that by hand (in particular, `icu-config`, which is neede for `node-stringprep` to build correctly (it'll just appear like a broken package otherwise which will be really disturbing))

### You Need

* a hipchat user for your hubot
* a hipchat api token for your hubot

### Setting up

Once you have that set, you'll want to export the necessary path vars.

* `HUBOT_HIPCHAT_TOKEN`
  * the sha-soup that your hipchat admin can generate
* `HUBOT_HIPCHAT_JID`
  * your hipchat bot's that probably looks like `2313_35124@chat.hipchat.com`
* `HUBOT_HIPCHAT_NAME`
  * the name the bot listens for when being mentioned (i.e. @botty)
* `HUBOT_HIPCHAT_PASSWORD`
  * the password you set for your hubot
* `HUBOT_HIPCHAT_ROOMS`
  * a comma separated list of jid/conference rooms that probably looks like `2313_room_name@conf.hipchat.com,2313_other_room@conf.hipchat.com,...`

### That's it
You should be able to take it from here.