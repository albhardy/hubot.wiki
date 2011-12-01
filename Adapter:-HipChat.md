## Getting Started

### Requirements

[HipChat adapter](https://github.com/hipchat/hubot-hipchat "HipChat adapter for Hubot"): `git clone https://github.com/hipchat/hubot-hipchat.git`

The HipChat adapter requires `node-stringprep` which, in turn, requires `icu-config` to be available in the path. If you're trying to play locally, then you need to install `icu4c`, which, conveniently, homebrew can take care of for you

    brew install icu4c

But brew will not link any of the utilities, you'll have to do that by hand (in particular, `icu-config`, which is needed for `node-stringprep` to build correctly (it'll just appear like a broken package otherwise which will be really disturbing)). You can link it with brew using `brew link icu4c`.

### You Need

* a hipchat user for your hubot
* a hipchat api token for your hubot

### Setting up
**Add hubot-hipchat as a dependency in package.json:**

    {
      "name":        "hosted-hubot",
      "version":     "0.2.0",
      "author":      "GitHub Inc.",
      "keywords":    "github hubot campfire bot",
      "description": "A simple helpful Robot for your Company",
      "licenses":     [{
        "type":       "MIT",
        "url":        "http://github.com/github/hubot/raw/master/LICENSE"
      }],
    
      "repository" : {
        "type" : "git",
        "url" : "http://github.com/github/hubot.git"
      },
    
      "dependencies": {
        "hubot": "2.0.4",
        "hubot-scripts": "2.0.2",
        "optparse": "1.0.3",
        "hubot-hipchat": "1.0.0"
      }
    }

**Setup necessary env vars:**

* `HUBOT_HIPCHAT_TOKEN`
  * the sha-soup that your hipchat admin can generate
  * heroku config:add HUBOT_HIPCHAT_TOKEN="your token here"
* `HUBOT_HIPCHAT_JID`
  * your hipchat bot's that probably looks like `2313_35124@chat.hipchat.com`
  * heroku config:add HUBOT_HIPCHAT_JID="2313_35124@chat.hipchat.com"
* `HUBOT_HIPCHAT_NAME`
  * the exact full name on the HipChat account for your bot (Example: "Gnomotron Bot")
  * heroku config:add HUBOT_HIPCHAT_NAME="Gnomotron Bot"
* `HUBOT_HIPCHAT_PASSWORD`
  * the password you set for your hubot
  * heroku config:add HUBOT_HIPCHAT_PASSWORD="your password here"
* `HUBOT_HIPCHAT_ROOMS`
  * You can leave this blank if you want your bot to join all your rooms, otherwise...
  * a comma separated list of jid/conference rooms that probably looks like `2313_room_name@conf.hipchat.com,2313_other_room@conf.hipchat.com,...`

**Setup your Procfile like so:**

`app: bin/hubot -a hipchat -n "Gnomotron Bot"`

### That's it
You should be able to take it from here.