# JS based

## Angular ?
+ [https://angular.io/](https://angular.io/)
+ https://thinkster.io/a-better-way-to-learn-angularjs
+ [AngularJS for Test-Driven Development](http://code.tutsplus.com/articles/new-course-angularjs-for-test-driven-development--cms-24345)
+ [https://docs.angularjs.org/api](https://docs.angularjs.org/api)

## YT API


### Get Subscription:
#### For Public Subscriptions:

```js
    return gapi.client.youtube.subscriptions.list({
      "part": "snippet",
      "channelId": "CHANNEL_ID",
      "fields": "kind,nextPageToken,items(snippet/resourceId)"
    })

```
   
#### For Private Subscriptions (needs OAuth beforehand):
```js
    return gapi.client.youtube.subscriptions.list({
      "part": "snippet",
      "mine": true,
      "fields": "kind,nextPageToken,items(snippet/resourceId)"
    })

```
### Get Channel ContentDetails (comma separated list):

```js
    return gapi.client.youtube.channels.list({
      "part": "snippet",
      "id": "CHANNEL_ID_1,CHANNEL_ID_2",
      "maxResults": 1,
      "pageToken": "",
      "fields": "kind,nextPageToken,items(kind,id,snippet(title,description,thumbnails/medium))"
    })

```

This gets the channel's upload playlist (among other things)
### Search Videos for Channel

```js
return gapi.client.youtube.search.list({
      "part": "snippet",
      "channelId": "CHANNEL_ID",
      "maxResults": 1,
      "order": "date",
      "pageToken": "",
      "publishedAfter": "",
      "type": "video",
      "fields": "kind,nextPageToken,items(id,snippet(publishedAt,title,description,thumbnails/medium))"
    })
```
Gets all necessary information on videos except length.

### Get Video Details For IDs (comma separated list):

```js
    return gapi.client.youtube.videos.list({
      "part": "contentDetails",
      "id": "VIDEO_ID_1,VIDEO_ID_2,VIDEO_ID_3",
      "fields": "kind,nextPageToken,items(id,contentDetails(duration))"
    })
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