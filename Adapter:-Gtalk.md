If you want Hubot to reside in your Gtalk messenger rather than a chatroom, this adapter would be useful. Adopted well with organizations that use gtalk as an enterprise app for their domain.

## Setting Up Environment Variables

The Gtalk adapter requires only 2 environment variables to be set to able to use it.

__Hubot v1.1.9 and v1.1.10__

* `HUBOT_GTALK_USERNAME`
* `HUBOT_GTALK_PASSWORD`

__After v1.1.11__, you have the ability to allow Hubot to automatically accept contact list requests. Prior to this, you had to have contact sharing enabled or log into gmail with Hubot's gmail account and accept requests.

* `HUBOT_GTALK_WHITELIST_DOMAINS`
* `HUBOT_GTALK_WHITELIST_USERS`

### Setting Config Variables on Heroku

To set these variables on a Hubot deployed to Heroku you can use the following command from the directory of your deployed Hubot.

```
# Hubot v1.1.9 & v1.1.10
heroku config:add HUBOT_GTALK_USERNAME="example@domain.com" HUBOT_GTALK_PASSWORD="account password"

# Hubot v1.1.11 or greater
heroku config:add HUBOT_GTALK_USERNAME="example@domain.com" HUBOT_GTALK_PASSWORD="account password" HUBOT_GTALK_WHITELIST_USERS="foo@domain.com,bar@domain.com" HUBOT_GTALK_WHITELIST_DOMAINS="foo.com,bar.com"
```

### Setting Config Variables Elsewhere

To set these variables on a Hubot deployed to a UNIX(-like) operating system you can use the following commands.

```
# v1.1.9 & v1.1.10
export HUBOT_GTALK_USERNAME="example@domain.com"
export HUBOT_GTALK_PASSWORD="account password"
# As of v1.1.11 - Accepting Contact List requests, you need above vars and the following (these are optional - if not set all requests will be allowed).
export HUBOT_GTALK_WHITELIST_DOMAINS="foo.com,bar.com,domain.com"
export HUBOT_GTALK_WHITELIST_USERS="foo@domain.com,bar@domain.com"
```

