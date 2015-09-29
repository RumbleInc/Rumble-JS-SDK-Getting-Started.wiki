Rumble Content SDK module helps to load all content (channels list, channel items list and articles) 
from Rumble Cloud.
 
In general, content has 3 layers of hierarchy:
1. Channels list
2. Channel items
3. Content item: article/photo gallery/video

Each layer has corresponding functions to retrieve the content.

So, you need to use next groups of functions in order to get the content.
 
## 1. Channels list ##

- [RumbleSDK.Content.getChannels](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.Content.html#.getChannels)

List can be in two different formats: flatten or nested.

Data scheme: [RumbleSDK.Content.Channels](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.Content.Channels.html) 
 
Sections are just a groups of channels. Channels can be: just feed, video gallery, photo 
gallery or just web link. 

Channel with type 'webLink' has no items. It's just a link to open inside your application. 

## 2. Channel items ##

- [RumbleSDK.Content.getChannel](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.Content.html#.getChannel) 
- [RumbleSDK.Content.getBreakingNews](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.Content.html#.getBreakingNews) 

Breaking news is a special channel with the same data scheme.
Items can be: article, photo gallery, video.

Item with type 'video' has no way to retrieve the details. Just use a link from the list to show the video.  

Data scheme: [RumbleSDK.Content.Channel](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.Content.Channel.html)

## 3. Content detailed item ##

- [RumbleSDK.Content.getItem](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.Content.html#.getItem) 
- [RumbleSDK.Content.getArticle](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.Content.html#.getArticle) 
- [RumbleSDK.Content.getPhotoGallery](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.Content.html#.getPhotoGallery) 

Function [getItem](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.Content.html#.getItem) is just a general 
and preferred way to retrieve a content item.

Data scheme: 
- article: [RumbleSDK.Content.Article](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.Content.Article.html),
- photo gallery: [RumbleSDK.Content.PhotoGallery](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.Content.PhotoGallery.html)
