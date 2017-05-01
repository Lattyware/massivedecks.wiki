Deploying Massive Decks shouldn't be too hard. The quickest and easiest way is to deploy to Heroku, as we do for our hosted instance at [https://massivedecks.herokuapp.com/](https://massivedecks.herokuapp.com/). You can, however, deploy Massive Decks anywhere that can host the scala application.

## Deploying to Heroku.

[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/Lattyware/massivedecks)

Press the button! This will take you to Heroku. You will need to change the `MD_HOST` configuration variable, to match the domain people will use to access your copy of Massive Decks. If you set up your own URL, use that, if you are using Heroku's default, this will be `yourappname.herokuapp.com` - where `yourappname` is the value you give for the _App Name_ field above the configuration variables. If you don't give one, Heroku will auto-generate that name, and you will need to look up the name used and then edit the `MD_HOST` configuration value afterwards in _Settings -> Config Variables_ on the app.

## Deploying to other environments.

If you want to deploy elsewhere, you will need to deploy [the Play Framework](https://www.playframework.com/documentation/2.5.x/Deploying). You will also need to compile the elm application (`elm make client/src/MassiveDecks.elm --output public/javascripts/MassiveDecks.js`).