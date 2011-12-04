# Deploying Hubot onto Heroku

I'm running Hubot on Heroku and didn't understand how to get it setup when I first started. I wanted to write a really simple step by step guide for anyone else having the same trouble (it's really simple, I just found it a little confusing).

Although I'm running Mac OS X Lion - I'm not going to install node etc. I don't want to test or develop Hubot locally. I just want to do the base minimum to get it going.

## Before you start...

You should have the following installed and setup.

1. [Ruby](http://www.ruby-lang.org/en/)
2. [Heroku Gem](http://devcenter.heroku.com/articles/heroku-command)
3. [Git](http://git-scm.com/download)

## Get the latest version of Hubot 

1. Visit https://github.com/github/hubot/downloads and choose the latest package.
2. Un-tar the package within your Download folder. `tar zxvf hubot-*.tar.gz`
3. Open the downloaded folder in Terminal `cd ~/Downloads/hubot`

**Note: The instructions only work for the Packaged Downloads from Hubot's git repository.  I.e. they do not work if you simply clone the Hubot repository into a directory and then push that to your heroku app!**

## Git, Go.

1. Once in the ~/Downloads/hubot folder within Terminal run `git init`
2. Add all files to the git repo `git add .`
3. Commit the files into the git repo `git commit -m "Initial commit"`

## Come in Heroku.

1. Create the heroku app `heroku create --stack cedar`
2. Push git files to heroku `git push heroku master`
3. Setup the workers `heroku ps:scale app=1`
4. Add redis addon `heroku addons:add redistogo:nano`*

      \* This requires a verified heroku account.

## Configuration

You will need the following information before you can configure Hubot to work with Campfire.
I suggest pasting the info into an empty document ready to paste into Terminal when you're ready.

1. Your Hubot campfire API key.

Create a new user in Campfire called Hubot (or whatever you want your robot to be called, if you change it's name from Hubot you will need to alter some of the code from github).

Login as the new user and click 'My Info' in campfire. You should see your API authentication token.

2. The numerical ID of each Campfire room you want Hubot to be present in.

When logged into Campfire, visit each of the rooms you want to use Hubot it. Look at the URL and you should see a numerical number after the final /. That's the number you need to make a note of.

3. Your Campfire subdomain.

This one is simple enough, if you login to Campfire with 'domain.campfirenow.com' then you need to make a note of 'domain'. I imagine you already know this though.

### Give Heroku your settings.

1. `heroku config:add HUBOT_CAMPFIRE_TOKEN="..."` Replace the `...` with your Hubot Campfire API token.
2. `heroku config:add HUBOT_CAMPFIRE_ROOMS="10,123"` Replace the `10` and `123` with your Campfire rooms.
3. `heroku config:add HUBOT_CAMPFIRE_ACCOUNT="domain"` Replace `domain` with your Campfire subdomain.

## Well done. Hubot is now installed on Heroku.

You may, from time to time, need to see what's going wrong with your bot. Simple run `heroku logs` to see your most recent log entries.

It may also be useful to restart the Heroku stack, to do this run `heroku restart`.

### Heroku Configuration tip

If you have added the config settings to Heroku via Terminal and you want to double-check that you've added the correctly run `heroku config` in Terminal to display all of your settings.
