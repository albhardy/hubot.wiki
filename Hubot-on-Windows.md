Thanks to the awesome 0.6.x releases of node.js and `npm` being included in node.js from 0.6.3 onwards, the Windows support node.js is very good. I'm going to outline the steps I used to get the Campfire and Shell adapters working with Hubot on Windows. Currently creating a Hubot instance isn't supported as some of the dependencies in `hubot-scripts` require C/C++ dependencies which need compiling. So this is getting Hubot running with the basic included scripts.

## Setup

* Download and install the node.js 0.6.3 onwards MSI installer
* Open either command prompt or PowerShell, which ever you prefer
* If you run `node -v` you should see the version number of node.js displayed
* If you run `npm -v` you should see the version number of node.js displayed
* You may want to check the permissions of the folder node.js was installed into to make sure you're able to write to it when you `npm install` packages.
* Clone the Hubot repository `git clone https://github.com/github/hubot.git` and change into that directory
* You will want to `npm install coffee-script -g` to install CoffeeScript globally
* You will then want to install the Hubot dependencies with `npm install` you should it output where it installed each dependency to
* You are now ready to run Hubot

## Running

### Shell

* If you run `coffee .\bin\hubot` you should be able to interact with the Hubot "REPL" shell adapter
* Press Ctrl+C or type `exit` to exit the shell adapter

### Campfire

You will want to set the usual environment variables for Campfire.

If you are using `cmd.exe` you will want to use the `set` command:

    C:\Users\username\Desktop\hubot> set HUBOT_CAMPFIRE_ACCOUNT=youraccount

    C:\Users\username\Desktop\hubot> set HUBOT_CAMPFIRE_ROOMS=403764,123432

    C:\Users\username\Desktop\hubot> set HUBOT_CAMPFIRE_TOKEN=yourrobotscampfireapitoken

If you are using PowerShell you will want to set the variables on `$Env`

    PS C:\Users\username\Desktop\hubot> $Env:HUBOT_CAMPFIRE_ACCOUNT="youraccount"

    PS C:\Users\username\Desktop\hubot> $Env:HUBOT_CAMPFIRE_ROOMS="403764,123432"

    PS C:\Users\username\Desktop\hubot> $Env:HUBOT_CAMPFIRE_TOKEN="yourrobotscampfireapitoken"

You will then be able to run Hubot with `coffee .\bin\hubot -a campfire`

Hopefully we will be able to work out a way for Windows users to be able to use the `hubot-scripts` scripts.