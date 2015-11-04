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

Rumble JS SDK have no external dependencies. Just include one javascript file to use the SDK. 
Choose one of the next approaches:

##### Tag `<script>` in browser #####

Paste the following code before the closing `</head>` tag. 

    <script type="text/javascript" src="//path/to/rumble-sdk.latest.min.js"></script>
    <script type="text/javascript">
        RumbleSDK.initialize({appID: '<rumble-api-key>'});
    </script>
    // use RumbleSDK in global scope

##### AMD (e.g. requirejs, webpack) #####

    requirejs(['./rumble-sdk.latest.min'], function(RumbleSDK) {
        RumbleSDK.initialize({appID: '<rumble-api-key>'});
    });

##### CommonJS (e.g. browserify, webpack, node.js) #####

    var RumbleSDK = require('./rumble-sdk.latest.min');
    RumbleSDK.initialize({appID: '<rumble-api-key>'});

<u>Note:</u> replace <**rumble-api-key**> with valid account id.<br/> To get one [Contact Rumble for further assistance](mailto:support@rumble.com)

3. Initialize and Start Using It!
---------

Use [RumbleSDK.initialize](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.html#.initialize) to initialize Rumble SDK within your app.