This document details the process of integrating the Rumble SDK with your JavaScript (server or browser) application. 
If you have any questions, don't hesitate to email us at [support@rumble.com](mailto:support@rumble.com)

1. Download
-----------

Just use one of the next approaches.

### Standalone ###

Download SDK script file and put it in your assets directory on your web-server.

### CDN ###

Just use next links:

- http: [http://cdn.rumble.me/sdk/latest/rumble-sdk.min.js](http://cdn.rumble.me/sdk/latest/rumble-sdk.min.js)
- https: [https://rumblewebapp.blob.core.windows.net/sdk/latest/rumble-sdk.min.js](https://rumblewebapp.blob.core.windows.net/sdk/latest/rumble-sdk.min.js)

2. Include
----------

Rumble JS SDK haven't any external dependency. You can just include one javascript file and use the SDK. 
Just choose one of the next approaches. 

### Tag `<script>` in browser ###

Paste the following code before the closing `</head>` tag. 

    <script type="text/javascript" src="//path/to/rumble-sdk.latest.min.js"></script>
    <script type="text/javascript">
        RumbleSDK.initialize({appID: '986a080e-4307-4a1e-8c73-72dbbeb07ede'});
    </script>
    // use RumbleSDK in global scope

### AMD (e.g. requirejs, webpack) ###

    requirejs(['./rumble-sdk.latest.min'], function(RumbleSDK) {
        RumbleSDK.initialize({appID: '986a080e-4307-4a1e-8c73-72dbbeb07ede'});
    });

### CommonJS (e.g. browserify, webpack, node.js) ###

    var RumbleSDK = require('./rumble-sdk.latest.min');
    RumbleSDK.initialize({appID: '986a080e-4307-4a1e-8c73-72dbbeb07ede'});

3. Use it
---------

The first thing you have to do is initialize SDK. Use [RumbleSDK.initialize](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.html#.initialize) for that.
