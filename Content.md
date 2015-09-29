Rumble Content SDK provides access to publishing content (e.g. channel list, channel content items like articles etc') located in Rumble Cloud.
 
In general, content has 3 layers of hierarchy:
* Channels list
* Channel items
* Content item: article/photo gallery/video

Each layer has corresponding methods for retrieving its content:
 
## 1. Channels list ##

- [RumbleSDK.Content.getChannels](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.Content.html#.getChannels)

List can be formatted in 2 ways: flatten or nested.

Data Model: [RumbleSDK.Content.Channels](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.Content.Channels.html) 
 
Sections are groups of channels. 

Channels can be of different types: feed, video gallery, photo 
gallery or a web link. 

`Note:` Channel with type 'webLink' has no items. (To use it just navigate to its URL)

## 2. Channel items ##

- [RumbleSDK.Content.getChannel](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.Content.html#.getChannel) 
- [RumbleSDK.Content.getBreakingNews](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.Content.html#.getBreakingNews) 

Breaking news is a special channel using the same model.

Items can be of the types: article, photo gallery, video.

Item of type 'video' has no details thus in order to present it just navigate to the webLinkURL property of that item.

Data Model: [RumbleSDK.Content.Channel](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.Content.Channel.html)

## 3. Content detailed item ##
Complex content items need separate loading thus require specific retrieval request. Not all the channel items are available in this layer as their structure is simpler therefore covered in the 'Channel items' section (like 'video' item)
- [RumbleSDK.Content.getItem](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.Content.html#.getItem) 
- [RumbleSDK.Content.getArticle](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.Content.html#.getArticle) 
- [RumbleSDK.Content.getPhotoGallery](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.Content.html#.getPhotoGallery) 

Function [getItem](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.Content.html#.getItem) is just a generic 
and preferred way to retrieve a content item by ID in cases where its type is unknown.

Data Model: 
- Article: [RumbleSDK.Content.Article](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.Content.Article.html),
- Photo gallery: [RumbleSDK.Content.PhotoGallery](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.Content.PhotoGallery.html)