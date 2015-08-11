- [RumbleSDK.Analytics.sendAdClickedEvent](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.Analytics.html#.sendAdClickedEvent) 
- [RumbleSDK.Analytics.sendPageViewEvent](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.Analytics.html#.sendPageViewEvent) 
- [RumbleSDK.Analytics.sendArticleBookmarkEvent](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.Analytics.html#.sendArticleBookmarkEvent) 
- [RumbleSDK.Analytics.sendArticleSelectedEvent](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.Analytics.html#.sendArticleSelectedEvent)
- [RumbleSDK.Analytics.sendArticleChangedEvent](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.Analytics.html#.sendArticleChangedEvent)
- [RumbleSDK.Analytics.sendArticleLikeEvent](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.Analytics.html#.sendArticleLikeEvent) 
- [RumbleSDK.Analytics.sendArticleLikeClickedEvent](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.Analytics.html#.sendArticleLikeClickedEvent)
- [RumbleSDK.Analytics.sendArticleReadEvent](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.Analytics.html#.sendArticleReadEvent) 
- [RumbleSDK.Analytics.sendArticleShareEvent](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.Analytics.html#.sendArticleShareEvent) 
- [RumbleSDK.Analytics.sendCommentsOpenedEvent](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.Analytics.html#.sendCommentsOpenedEvent) 
- [RumbleSDK.Analytics.sendCommentsClosedEvent](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.Analytics.html#.sendCommentsClosedEvent) 
- [RumbleSDK.Analytics.sendVideoStartedEvent](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.Analytics.html#.sendVideoStartedEvent) 
- [RumbleSDK.Analytics.sendVideoADStartedEvent](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.Analytics.html#.sendVideoADStartedEvent) 
- [RumbleSDK.Analytics.sendSyndicationLinkClickEvent](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.Analytics.html#.sendSyndicationLinkClickEvent)
- [RumbleSDK.Analytics.sendChannelChangedEvent](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.Analytics.html#.sendChannelChangedEvent) 
- [RumbleSDK.Analytics.sendChannelChosenEvent](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.Analytics.html#.sendChannelChosenEvent) 
- [RumbleSDK.Analytics.sendReadingPaneClosedEvent](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.Analytics.html#.sendReadingPaneClosedEvent) 
- [RumbleSDK.Analytics.sendLinkClickedEvent](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.Analytics.html#.sendLinkClickedEvent) 
- [RumbleSDK.Analytics.sendFontSizeChangedEvent](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.Analytics.html#.sendFontSizeChangedEvent) 

**Aggregated Advertisement events**

Approach for logging advertisement oriented events which are not sent immediately to analytic providers 
but rather accumulated during an entire session until sent (flushed) by calling sendAggregatedAdEvent() method. 
This approach is taken for reducing network traffic and battery usage due the intensity of advertisement oriented 
event invocations. 
 
- [RumbleSDK.Analytics.addAggregatedAdEvent](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.Analytics.html#.addAggregatedAdEvent) 
- [RumbleSDK.Analytics.sendAggregatedAdEvent](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.Analytics.html#.sendAggregatedAdEvent) 
