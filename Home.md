# docker-csgoserver

A simple Counter Strike: Global Offensive server without any voodoo

## Usage

#### Get latest image

    docker pull methanol/docker-csgoserver:latest

#### Run server with minimal settings

Without specifying a Game Server Login Token the server will be restricted to LAN connections only. Go to https://steamcommunity.com/dev/managegameservers and create a GSLT.

    docker run -e GSLT="<your-gslt-here> -p 27015:27015/tcp -p 27015:27015/udp -d methanol/docker-csgoserver

Visit the [Wiki](https://github.com/captaintuna/docker-csgoserver/wiki) for more advanced settings
