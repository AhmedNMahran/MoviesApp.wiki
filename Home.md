Welcome to the MoviesApp wiki!
This is my graduation project at Google's Mobile App Launchpad (MAL) held in Egypt.

# Brief
**MoviesApp** uses [The Movie DB](Themoviedb.org)'s api to get movies data.
You can get Movies either by **Most Popular** or  **Top Rated**
clicking on the movie will view its details, where you can view a list of reviews or trailers below the movie's info.

#Important
in: app/build.gradle you have to put your api key from [The Movie DB](https://www.themoviedb.org/) and replace it here 
`buildConfigField "String", "API_KEY", ""`

#Screenshots
![Screenshot](https://github.com/AhmedNMahran/MoviesApp/blob/master/device-2016-09-16-145335.png)![Screenshot](https://github.com/AhmedNMahran/MoviesApp/blob/master/device-2016-09-16-145443.png)![Screenshot](https://github.com/AhmedNMahran/MoviesApp/blob/master/device-2016-09-16-145507.png)![Screenshot](https://github.com/AhmedNMahran/MoviesApp/blob/master/device-2016-09-16-145716.png)

# Libraries Used
The app uses Native [HTTPURLConnection](https://developer.android.com/reference/java/net/HttpURLConnection.html) which comes with the Android SDK.

[Active Android](http://www.activeandroid.com/) for database (**ORM**).

[Gson](https://github.com/google/gson) for Json/Pojo mapping.

[Picasso](http://square.github.io/picasso/) for image loading and caching.

[Connection Buddy](https://github.com/zplesac/android_connectionbuddy) for internet change detection.

