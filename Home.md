# Quick start

## Download the required files
```shell
mkdir ./nmdownloader
cd ./nmdownloader

wget -O compose.yml https://github.com/alexNMD/nmdownloader/releases/latest/download/compose.yaml
wget -O .env https://github.com/alexNMD/nmdownloader/releases/latest/download/example.env
```

## Populate the .env file with custom values
### Donwloader
| Variable                   | Explanation                                                                                                                            |
|----------------------------|----------------------------------------------------------------------------------------------------------------------------------------|
| DOWNLOAD_PATH  | Location where your downloaded files are stored.   

### Discord
| Variable                   | Explanation                                                                                                                            |
|----------------------------|----------------------------------------------------------------------------------------------------------------------------------------|
| DISCORD_TOKEN              | The bot authentication token from Discord Developer Portal. Required to connect and authenticate your bot with Discord's API.          |
| DISCORD_ADMINS             | JSON style list of Discord user IDs who have administrator privileges for bot commands and settings. Example: [1234] |
| DISCORD_DEFAULT_CHANNEL_ID | The default Discord channel ID where the bot will send messages or notifications if no specific channel is specified.                  |

### themoviedb (TMDB)
| Variable                   | Explanation                                                                                                                            |
|----------------------------|----------------------------------------------------------------------------------------------------------------------------------------|
| TMDB_API_KEY  | Authentication API KEY to allow the downloader to fetch poster from TMDB Api.   

### Download plugins
#### 1fichier
| Variable                   | Explanation                                                                                                                            |
|----------------------------|----------------------------------------------------------------------------------------------------------------------------------------|
| UNFICHIER_API_TOKEN  | Authentication token for the file download service API. Used to authorize and authenticate requests to download files.   

## Start the containers
```
docker compose up -d
```

# Try the web apps
- App: http://_hostname_:8000
- Flower: http://_hostname_:5555