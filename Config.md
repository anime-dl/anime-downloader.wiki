## Config

You can configure the tool to suit your needs by using `config.json`.

You can find it in `~/.config/anime-downloader` for linux.
On windows, probably under AppData.

You can override the settings in the `config.json`, with command line arguments.

The default config file is given below.

```json
{
    "dl": {
        "download_dir": ".",
        "force_download": false,
        "log_level": "INFO",
        "player": null,
        "quality": "720p",
        "skip_download": false,
        "url": false
    },
    "watch": {
        "log_level": "INFO",
        "quality": "720p"
    }
}
```
NOTE:
- If you set `player` in `dl`, the tool will never download, only play in the set player.
- If you set `force_download`, it will redownload even if the epiosde has already been downloaded.