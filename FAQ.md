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

| Provider                                  | Works     | Dub support | Quality Selection | Other notes                                                                                             |
|-------------------------------------------|-----------|-------------|-------------------|---------------------------------------------------------------------------------------------------------|
| [Gogoanime](https://gogoanime.io)         | Yes       | Yes         | No                | More serves/quality selection is possible. Can be fixed with SelScrape                                  |
| [Kissanime](https://kissanime.ru)         | No        | Yes         | No                | Fix will get merged soon                                                                                |
| [Kisscartoon](https://kisscartoon.is)     | Yes       | No          | No                | Needs selenium                                                                                          |
| [Twist.moe](https://twist.moe)            | Yes       | No          | No                | High quality and fast speeds. Blocked by some ISP:s. Can not be streamed (using the `--play` flag).     |
| [Animepahe](https://animepahe.com)        | Mostly    | No          | Yes               |                                                                                                         |
| [Animeflv](https://animeflv.net)          | No        | No          | No                | Can be fixed with SelScrape                                                                             |
| [Itsaturday](http://www.itsaturday.com)   | Yes       | No          | No                | No anime, Very select amout of shows                                                                    |
| [Animefreak](https://www.animefreak.tv)   | Yes       | No          | No                |                                                                                                         |
| [Animeflix](https://animeflix.io)         | Yes       | Yes         | No                | Quality selection could be added. Very slow                                                             |
| [Dubbedanime](https://dubbedanime.net)    | Yes       | Yes         | No                |                                                                                                         |
| [Animeout](https://animeout.xyz)          | Yes       | No          | No                |                                                                                                         |
| [Animerush](https://animerush.tv/)        | Yes       | No          | No                |                                                                                                         |
| [Animesimple*](https://animesimple.com)   | Yes       | Yes         | No                |                                                                                                         |
| [Kickass](https://kickassanime.rs)        | Sometimes | Yes         | No                | Unreliable as the servers are very inconsistent                                                         |
| [Dreamanime*](https://dreamanime.fun)     | Yes       | Yes         | No                | Needs fallback servers                                                                                  |
| [Ryuanime*](https://www4.ryuanime.com/)   | Yes       | Yes         | No                | Needs fallback servers                                                                                  |
| [Erai-raws](https://erai-raws.info)       | Yes       | No          | Yes               | Small library                                                                                           |
| [Watchmovie](https://watchmovie.movie)    | Yes       | Yes         | No                | Got movies, TV-Shows and anime. More servers could be added                                             |
| [Animekisa](https://animekisa.tv)         | Sometimes | Yes         | Yes               | Gcloud API gives errors when scraping too many episodes                                                 |
| [Nyaa](https://nyaa.si/)                  | Yes       | Yes         | Yes               | Can give errors if there's no default torrent manager There's a setting in config to use aria2 instead. |
| [Animedaisuki](https://animedaisuki.moe/) | Yes       | No          | No                |                                                                                                         |
| [Animevibe](https://animevibe.tv/)        | Yes       | Yes         | No                |                                                                                                         |
| [Yify](https://yify.mx/)                  | Yes       | No          | No                | Small anime library                                                                                     |
| [Animefree](https://kissanimefree.xyz)    | Yes       | Yes         | No                | Quality selection can get added                                                                         |
| [Vostfree](https://vostfree.com)          | Yes       | Yes         | No                | French site                                                                                             |
| [Voiranime](https://voiranime.com/)       | Yes       | Yes         | No                | French site. More extractors can get added.                                                             |
| [Vidstream](https://vidstreaming.io/)     | Yes       | Yes         | No                | Big library                                                                                             |

*These are copies and provide the same links and search results. Animesimple is recommended as it supports server select through config.