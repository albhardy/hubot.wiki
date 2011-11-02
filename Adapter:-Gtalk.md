If you want Hubot to reside in your Gtalk messenger rather than a chatroom, this adapter would be useful. Adopted well with organizations that use gtalk as an enterprise app for their domain.

## Setting Up Environment Variables

The Gtalk adapter requires only 2 environment variables to be set to able to use it.

* `HUBOT_GTALK_USERNAME`
* `HUBOT_GTALK_PASSWORD`

### Setting Config Variables on Heroku

To set these variables on a Hubot deployed to Heroku you can use the following command from the directory of your deployed Hubot.

```
heroku config:add HUBOT_GTALK_USERNAME="example@domain.com" HUBOT_GTALK_PASSWORD="account password"
```

### Setting Config Variables Elsewhere

To set these variables on a Hubot deployed to a UNIX(-like) operating system you can use the following commands.

```
export HUBOT_GTALK_USERNAME="example@domain.com"
export HUBOT_GTALK_PASSWORD="account password"
```