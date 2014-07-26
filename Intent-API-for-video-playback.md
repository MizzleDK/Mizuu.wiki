Mizuu includes an amount of extra meta data when playing video files. This data is available to video players through Intent extras, and can be used to provide users with an enhanced video viewing experience.

This page will provide developers of video players with an overview of which data is available when playing files from Mizuu. The data is available with Mizuu 2.2 or newer.

**Important:** Always perform null-checks to see if the Intent extras are available. Also, please note that local cover paths in some cases may point to non-existing images, so you should always check if the file exists before decoding it.

## General videos

* **“title”** _(String)_

   Get the title of the video, movie or TV show episode.

## Movies

* **“plot”** _(String)_

   Get the plot / description of the movie.

* **“date”** _(String)_

   Get the release date of the movie. Formatted as YYYY-MM-DD, if available.

* **“rating”** _(Double)_

   Get the rating of the movie as a Double value between 0.0 and 10.0.

* **“cover”** _(String)_

   Get the file path to the cover art of the movie. The path can be both local and to a server, so check if the path starts with “http” to determine which kind it is.

* **“genres”** _(String)_

   Get the genres of the movie. Genres are comma-separated if there are more than one.


## TV show episodes

* **“plot”** _(String)_

   Get the plot / description of the TV show episode.

* **“date”** _(String)_

   Get the air date of the TV show episode. Formatted as YYYY-MM-DD, if available.

* **“rating”** _(Double)_

   Get the rating of the TV show episode as a Double value between 0.0 and 10.0.

* **“cover”** _(String)_

   Get the file path to the episode photo. The path can be both local and to a server, so check if the path starts with “http” to determine which kind it is.

* **“episode”** _(String)_

   Get the episode number of the TV show episode. Represented as “##”, even if the number is a single digit, hence a String rather than an integer.

* **“season”** _(String)_

   Get the season number of the TV show episode. Represented as “##”, even if the number is a single digit, hence a String rather than an integer.

## Retrieving data from Intent extras

This simple example will show you how to get the title of a video through Intent extras:

```java
Intent intent = getIntent();
String title = intent.getStringExtra("title", "fallback"); // use a fallback value if nothing is found
```

This simple example will show you gow to get the rating of a video through Intent extras:

```java
Intent intent = getIntent();
Double rating = intent.getDoubleExtra("rating", 0.0); // Fallback to 0.0 if nothing is found
```

## Applications making use of Mizuu's extra data

The following listed applications make use of some or all of the extra metadata provided by Mizuu's Intent API:

* [BubbleUPnP](https://play.google.com/store/apps/details?id=com.bubblesoft.android.bubbleupnp)
* [MX Player](https://play.google.com/store/apps/details?id=com.mxtech.videoplayer.pro) (ad-supported and pro)
* [VLC for Android (beta)](https://play.google.com/store/apps/details?id=org.videolan.vlc.betav7neon)

Is your application missing? Feel free to add it!