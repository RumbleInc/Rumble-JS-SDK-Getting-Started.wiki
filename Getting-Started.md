This document details the process of integrating the Rumble SDK with your JavaScript (server or browser) application. 
If you have any questions, don't hesitate to email us at [support@rumble.com](mailto:support@rumble.com)

1. Download
-----------

Choose one of the following methods for integrating Rumble SDK:

#### Standalone ####

Download SDK script file and put it in your assets directory on your web-server.

#### CDN ####

Use one of the following url's:

- http: [http://cdn.rumble.me/sdk/latest/rumble-sdk.min.js](http://cdn.rumble.me/sdk/latest/rumble-sdk.min.js)
- https: [https://rumblewebapp.blob.core.windows.net/sdk/latest/rumble-sdk.min.js](https://rumblewebapp.blob.core.windows.net/sdk/latest/rumble-sdk.min.js)

2. Include
----------
Choose one of the following options:
* [Synchronous loading](Synchronous%20loading)
* [Async loading](Async%20Loading) - For Passive Analytics only


3. Initialize and Start Using It!
---------

Use [RumbleSDK.initialize](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.html#.initialize) to initialize Rumble SDK within your app.