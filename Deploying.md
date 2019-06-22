# Configuration

The configuration file is [`config.json5`](https://github.com/Lattyware/massivedecks/blob/v2/server/config.json5) and should be well documented on the options contained. The defaults should be reasonable, except in a live environment you will need to set `secret` to a real value. You can run `npm run generate-secret` in the server project to generate an appropriate value.

# Application

## Docker

The quickest and easiest way to deploy a build of Massive Decks is to use [the docker images](https://hub.docker.com/u/massivedecks).

The project contains a [`docker-compose.yml`](https://github.com/Lattyware/massivedecks/blob/v2/docker-compose.yml) which can be used very simply to deploy the game: simply run `docker-compose up`.

If you want to build your own deployment, you can use the two `Dockerfile`s to build your own images then deploy those in the same way.

## Manually

There are two core components to Massive Decks - the client and the server. The server is an node application. To build it do `npm run build` in the server application. Then you can then take the compiled application in `dist` and run `node index.js`. Note that this server is not intended to be public-facing. You should always have a more robust reverse-proxy in front of it.

The client is an Elm application. This can again be built with `npm run build`. The result will be static files in `dist` you must then serve.

In general, you can kill two birds with one stone and serve the static files while reverse proxying the game server with the same public web server. See [`nginx.conf`](https://github.com/Lattyware/massivedecks/blob/v2/client/nginx.conf) in the client project for an example of how [nginx](https://www.nginx.com/) can be configured for this task - it should be easy enough to adapt for other servers.