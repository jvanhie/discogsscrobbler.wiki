#Discogs Scrobbler
This Android app provides a convenient way of browsing Discogs and managing your collection. It also supports scrobbling releases to Last.fm, after you listened to a physical record or before/during.

This is a one man hobby project, but I use this app myself extensively, so it's in my best interest to keep everything working as smooth as possible. This does imply that I try to use this app as a testing ground for Android features and libraries I want to try out, so if you're wondering, "did it really have to be implemented like this?" -yes.

Both Last.fm and Discogs collection support can be disabled, so that if you don't have accounts for any of these services, you can still search the entire Discogs catalog, but without images (see further). _After August 15 2014 the Discogs search API will not allow queries without an account, so the app becomes mightily pointless without a Discogs Account_

##limitations
###Images
Without a discogs login and password, images will not load. This is due to the fact that Discogs has changed their usage policy so that for api calls to images a user needs to be authenticated and all users of one app can only download 1000 images per day. This app tries to rudimentary load balance it's users so that the image limit is less strict, but you can even choose to use or create your own api key so that you don't have to worry about this limit.

###Price suggestions
Discogs has a nifty feature, where it can provide suggested retail values for most releases, depending on the quality. But since this is a seller feature, you need to minimally complete your discogs seller profile before it is enabled in the Discogs API.

###Multiple identical releases in Discogs collection
If you, for some reason, have multiple instances of the same Discogs release in your collection, the app will only show one instance (the first it encounters). This might be fixed later if multiple users want this functionality, but requires a database redesign (not fond of that).