## Installing dependencies
First, we'll install all of the dependencies necessary to get Hubot up and running. This tutorial is written for Ubuntu, so we'll be using aptitude.
``` cli
# apt-get install build-essential libssl-dev git-core redis-server libexpat1-dev
```

Now, download, extract, and install Node.js:
``` cli
# wget http://nodejs.org/dist/v0.6.9/node-v0.6.9.tar.gz
# tar xf node-v0.6.9.tar.gz -C /usr/local/src && cd /usr/local/src/node-v0.6.9
# ./configure && make && make install
```

And use NPM to install CoffeeScript:
``` cli
# npm install -g coffee-script
```
## Installing Hubot
We'll be installing Hubot to /opt, but any directory should work.
``` cli
# cd /opt
# git clone git://github.com/github/hubot.git && cd hubot
# npm install
```

And that's pretty much it for the install. See the next sections for more information on getting Hubot started.

## Running Hubot
In order to run Hubot, you may need to export some environment variables for your adapter. See [the rest of the wiki](https://github.com/github/hubot/wiki) for more information. For example, to use the Campfire adapter, we would export the following values:
``` bash
export HUBOT_CAMPFIRE_ACCOUNT="Campfire Account Subdomain"
export HUBOT_CAMPFIRE_TOKEN="API Token for Hubot user"
export HUBOT_CAMPFIRE_ROOMS="room,ids,separated,by,commas"
```

Now we can start Hubot:
``` cli
# /opt/hubot/bin/hubot --name mcfly --adapter campfire
```
### Hubot startup script
For extra credit, you can use this wrapper script to quickly daemonize Hubot. It will export the necessary environment variables and automatically restart Hubot in the event of failure. This version is written with the Campfire adapter in mind, and I'm storing it in /opt/hubot/run.
``` bash
#!/bin/bash
##
## Wrapper for Hubot startup
##
 
HUBOT="/opt/hubot/bin/hubot"
NAME="mcfly"
ADAPTER="campfire"
HUBOT_CAMPFIRE_TOKEN="deadbeefdeadbeefdeadbeefdeadbeef"
HUBOT_CAMPFIRE_ACCOUNT="subdomain"
HUBOT_CAMPFIRE_ROOMS=8675309
OPTS="--name ${NAME} --adapter ${ADAPTER}"
 
export HUBOT_CAMPFIRE_TOKEN
export HUBOT_CAMPFIRE_ACCOUNT
export HUBOT_CAMPFIRE_ROOMS
 
until ${HUBOT} ${OPTS}; do
        echo "Hubot crashed with exit code $?. Restarting." >&2
        sleep 5
done
```

Make sure the script is executable with `chmod +x /opt/hubot/run` and [run it in a screen session](http://aperiodic.net/screen/quick_reference) so it does not terminate when you close your shell.