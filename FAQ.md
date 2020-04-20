=======================================

Read the docs first! It contains everything you need:
http://anime-downlader.readthedocs.io/

=======================================

Q: **How do I change the default download location?**

A: Change "download_dir" in the config (https://anime-downlader.readthedocs.io/en/latest/usage/config.html)

Q: **I'm getting syntax error after I changed my download dir**

A: Replace the backslashes with forward slashes. For example change `C:\Downloads\Anime` to `C:/Downloads/Anime`

Q: **What provider should I choose?**

A: Depends on what you want. Here are all providers. Ping me if there's anything wrong or I should add something.

:heavy_check_mark: and :x: means good and bad. Easier to see than tbumbs up/down emojis and accessible to everyone.



**Gogoanime** https://gogoanime.io

:heavy_check_mark: Sub and dub

:x: Very unrelibale (The downloads I tested timed out)

*Dev note*:
Adding more servers from Gogoanime is possible. Quality selection is also possible.

**Kissanime** https://kissanime.ru

:x: Doesn't work (Cloudflare)

:x: Officially not supported

*Dev note*:
Could probably be possible to revive, using the only server without CAPTCHA

**kisscartoon** https://kisscartoon.is

:x: Doesn't work (Cloudflare)

*Dev note*:
Could be revived using cloudscraper

**Twist.moe**

:heavy_check_mark: High quality

:heavy_check_mark: Reliable

:x: Has to be downloaded to play

:x: Sub only

:x: No quality selection

:x: Blocked by some ISP:s

**Animepahe** https://animepahe.com

:heavy_check_mark: High quality

:heavy_check_mark: Quality selection 

:x: Sub only

**Animeflv** https://animeflv.net

:x: Doesn't work (Cloudflare)

*Dev note*:
Could be revived using cloudscraper

**Itsaturday** http://www.itsaturday.com

:x: No anime

:x: Very select amout of shows

:x: No quality selection

:x: Unrelibale

**Animefreak** https://www.animefreak.tv

:x: Sub only 

:x: No quality selection

**Animeflix** https://animeflix.io

:heavy_check_mark: Sub and dub

:x: No quality selection

*Dev note*:
Quality selection could easily be added

**Dubbedanime** https://dubbedanime.net

:x: Prioritizes dub (without the option to choose sub)

:x: No quality selection

*Dev note*:
More servers can be added and sub selection is possible

**Animeout** https://animeout.xyz

:x: Sub only 

:x: No quality selection

**Animerush** https://animerush.tv/

:x: Sub only 

:x: No quality selection

**Animesimple** https://animesimple.com

:heavy_check_mark: Sub and dub

:x: No quality selection

**Kickass** https://kickassanime.rs

:heavy_check_mark: Sub and dub

:heavy_check_mark: Large library

:x: No quality selection

:x: Unrelibale with new shows (Not all servers are added)

*Dev note*:
The haloani extractor should be using recursion instead of a for loop

**Dreamanime** https://dreamanime.fun

:heavy_check_mark: Sub and dub

:x: No quality selection

*Dev note*:
Server select in config isn't supported

**Ryuanime** https:/ryuanime.com

:heavy_check_mark: Sub and dub

:x: No quality selection

*Dev note*:
Server select in config isn't supported

**Erai-raws** https://erai-raws.info

:heavy_check_mark: Quality selection 

:x: Sub only 

:x: Small library

**Watchmovie** https://watchmovie.movie

:heavy_check_mark: Movies and TV-series

:heavy_check_mark: Quality selection

:x: Small anime library

**Animekisa** https://animekisa.tv

:heavy_check_mark: Sub and dub

:heavy_check_mark: Quality selection

:x: Gcloud api gives errors when scraping too many episodes

*Dev note*:
Should probably change the default server