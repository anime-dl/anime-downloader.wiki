# `watch`

![gif](https://thumbs.gfycat.com/FrailSmallGosling-size_restricted.gif)

`anime watch` can be a all in one solution for your anime needs. Currently only supports 9anime.

`watch` will track your progress through an anime and thus make your life easier.

**NOTE:** You need [mpv](https://mpv.io/) to use this subcommand.

```
CONTROLS IN MPV:
> : Next episode
< : Previous episode
q : Quit
```

## `anime watch --new`

This command adds an anime to your watch list. 

If you run `anime watch --new`, you will be prompted to enter a search term. If you already know what to search for, use `anime watch <search term> --new`. You can then select an anime to be added to the watch list.
```
$ anime watch 'code geass' --new 
 1: Code Geass: Nunnally in Wonderland      	OVA                 
 2: Code Geass: Fukkatsu no Lelouch         	Preview | Ep 2 Previ
 3: Code Geass: Lelouch of the Rebellion (Du	DUB | Ep 25/25      
 4: Code Geass: Hangyaku no Lelouch Recaps  	Special | Ep 2/2    
 5: Code Geass: Lelouch of the Rebellion R2 	Ep 25/25            
 6: Code Geass: Hangyaku no Lelouch III - Ou	Preview             
 7: Code Geass: Hangyaku no Lelouch I - Koud	Movie               
 8: Code Geass: Hangyaku no Lelouch II - Han	Preview             
 9: Code Geass: Lelouch of the Rebellion    	Ep 25/25            
10: Code Geass: Lelouch of the Rebellion R2 	DUB | Ep 25/25        

Enter the anime no:  [1]: 9
INFO:Selected Code Geass: Lelouch of the Rebellion
INFO:Extracting episode info from page
INFO:Added Code Geass: Lelouch of the Rebellion to watch list.
```

## `anime watch --list`

This command lists your watch list.

```
$ anime watch --list            
 SlNo |                Name                 |   Eps    |    Type   
-----------------------------------------------------------------
    1 | Code Geass: Lelouch of the Rebellio |    0/25  | TV Series 
```

## `anime watch <anime_name>`

This command will fuzzy match `<anime_name>` with your watch list and will play the best one.