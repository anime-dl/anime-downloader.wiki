=======================================

Read the docs first! It contains everything you need:
http://anime-downlader.readthedocs.io/

=======================================

Q: **How do I change the default download location?**

A: Change "download_dir" in the config (https://anime-downlader.readthedocs.io/en/latest/usage/config.html)

Q: **I'm getting syntax error after I changed my download dir**

A: Replace the backslashes with forward slashes. For example change `C:\Downloads\Anime` to `C:/Downloads/Anime`

Q: **What provider should I choose?**

A: Depends on what you want. Here are all providers. 

| Provider     | Works     | Dub support | Quality Selection | Other notes                                                                                             |
|--------------|-----------|-------------|-------------------|---------------------------------------------------------------------------------------------------------|
| Gogoanime    | No        | Yes         | No                | More serves/quality selection is possible. Can be fixed with SelScrape                                  |
| Kissanime    | No        | Yes         | No                | Can be fixed with SelScrape                                                                             |
| Kisscartoon  | No        | No          | No                | Can be fixed with SelScrape                                                                             |
| Twist.moe    | Yes       | No          | No                | High quality and fast speeds. Blocked by some ISP:s                                                     |
| Animepahe    | Yes       | No          | Yes               |                                                                                                         |
| Animeflv     | No        | No          | No                | Can be fixed with SelScrape                                                                             |
| Itsaturday   | Yes       | No          | No                | No anime, Very select amout of shows                                                                    |
| Animefreak   | Yes       | No          | No                |                                                                                                         |
| Animeflix    | Yes       | Yes         | No                | Quality selection could be added. Very slow                                                                        |
| Dubbedanime  | Yes       | Yes         | No                |                                                                                                         |
| Animeout     | Yes       | No          | No                |                                                                                                         |
| Animerush    | Yes       | No          | No                |                                                                                                         |
| Animesimple* | Yes       | Yes         | No                |                                                                                                         |
| Kickass      | Sometimes | Yes         | No                | Unreliable as the servers are very inconsistent                                                         |
| Dreamanime*  | Yes       | Yes         | No                | Needs fallback servers                                                                                  |
| Ryuanime*    | Yes       | Yes         | No                | Needs fallback servers                                                                                  |
| Erai-raws    | Yes       | No          | Yes               | Small library                                                                                           |
| Watchmovie   | Yes       | Yes         | No                | Got movies, TV-Shows and anime. More servers could be added                                                                       |
| Animekisa    | Sometimes | Yes         | Yes               | Gcloud API gives errors when scraping too many episodes                                                 |
| Nyaa         | Yes       | Yes         | Yes               | Can give errors if there's no default torrent manager There's a setting in config to use aria2 instead. |
| Animedaisuki | Yes       | No          | No                |                                                                                                         |

*These are copies and provide the same links and search results. Animesimple is recommended as it supports server select through config.