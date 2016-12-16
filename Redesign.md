# JS based

## Angular ?
+ [https://angular.io/](https://angular.io/)
+ https://thinkster.io/a-better-way-to-learn-angularjs
+ [AngularJS for Test-Driven Development](http://code.tutsplus.com/articles/new-course-angularjs-for-test-driven-development--cms-24345)
+ [https://docs.angularjs.org/api](https://docs.angularjs.org/api)

## YT API


### Get Subscription:
#### For Public Subscriptions:

```
GET https://www.googleapis.com/youtube/v3/subscriptions?part=snippet&channelId={CHANNEL_ID}&key={YOUR_API_KEY}
```
   
#### For Private Subscriptions (needs OAuth beforehand):
```
GET https://www.googleapis.com/youtube/v3/subscriptions?part=snippet&mine=true&key={YOUR_API_KEY}
```
### Get Channel ContentDetails (comma separated list):

```
GET https://www.googleapis.com/youtube/v3/channels?part=contentDetails&id=UC29ju8bIPH5as8OGnQzwJyA&key={YOUR_API_KEY}
```

This gets the channel's upload playlist (among other things)
### Get Playlist Item 

```
GET https://www.googleapis.com/youtube/v3/playlistItems?part=snippet&playlistId=UU29ju8bIPH5as8OGnQzwJyA&key={YOUR_API_KEY}
```
Gets all necessary information on videos except length.

### Get Video Details For IDs (comma separated list):
```
GET https://www.googleapis.com/youtube/v3/videos?part=contentDetails&id=qlirTrakTbE&key=
{YOUR_API_KEY}
```






`<script src="https://apis.google.com/js/client.js?onload=googleApiClientReady"></script>`
`var request = gapi.client.youtube.channels.list`

## GUI

### Sorting And Filtering

+ [Isotope](http://isotope.metafizzy.co/)
+ [MixItUp 2](https://mixitup.kunkalabs.com/)

## DB
 
+ [PouchDB](https://pouchdb.com/) maybe Sync over multiple Devices
    + [Tutorial: Building an Offline First App with PouchDB](http://www.sitepoint.com/building-offline-first-app-pouchdb/)
    + [angular-pouchdb](https://github.com/angular-pouchdb/angular-pouchdb)