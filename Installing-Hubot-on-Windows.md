## Install NodeJS

Download NodeJS – preferably 32-bit version to have better node-gyp compatibility on Windows
 
Check node installation using `where node` command
 
Install following NPM Modules: `npm install -g yo generator-hubot coffee-script`
 
Check yo and coffee script installation using `yo` and `coffee` command
 
## Install Hubot

Run following command:

    mkdir hubot
    cd hubot
    yo hubot

Use suggested default values or edit accordingly 
Edit `example.coffee` scripts for testing
Run hubot via command prompt `bin\hubot`
 
## Troubleshooting 

If you encounter ERROR Error: EINVAL. Read – delete `.hubot-history` file
http://codeimpossible.com/2015/01/01/EINVAL-read-when-running-Hubot-locally/
 
Remove `"hubot-heroku-keepalive"` and `"hubot-redis-brain"` on `external-scripts.json` to remove Heroku Warning message and disable Redis (if you don't have it installed)
 
 