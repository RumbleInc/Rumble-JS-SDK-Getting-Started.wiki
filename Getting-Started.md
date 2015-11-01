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
 [Synchronous loading](Synchronous%20loading)
###Synchronous loading
Rumble JS SDK have no external dependencies. Just include one javascript file to use the SDK. 
Choose one of the next approaches:

##### Tag `<script>` in browser #####

Paste the following code before the closing `</head>` tag. 

    <script type="text/javascript" src="//path/to/rumble-sdk.latest.min.js"></script>
    <script type="text/javascript">
        RumbleSDK.initialize({appID: '986a080e-4307-4a1e-8c73-72dbbeb07ede'});
    </script>
    // use RumbleSDK in global scope

##### AMD (e.g. requirejs, webpack) #####

    requirejs(['./rumble-sdk.latest.min'], function(RumbleSDK) {
        RumbleSDK.initialize({appID: '986a080e-4307-4a1e-8c73-72dbbeb07ede'});
    });

##### CommonJS (e.g. browserify, webpack, node.js) #####

    var RumbleSDK = require('./rumble-sdk.latest.min');
    RumbleSDK.initialize({appID: '986a080e-4307-4a1e-8c73-72dbbeb07ede'});

###Async loading - For Passive Analytics only
Read more about passive analytics mode here [Analytics Home](Analytics)<br/>
Paste the following code before the closing `</body>` tag.

    <script type="text/javascript">
    (function(r, u, m, b, l, e, s, d, k) {
        s = u.createElement('script'); s.onload = s.onreadystatechange = function() {
        if (!k && (!this.readyState || this.readyState === 'loaded' || this.readyState === 'complete')) {
        k = 1; r[b].initialize({appID: l, isProduction: e}); }};
        s.async = 1; s.src = m; d = u.getElementsByTagName('script')[0];
        d ? d.parentNode.insertBefore(s, d) : (u.getElementsByTagName('head')[0]).appendChild(s);
    })(window, document, 'http://cdn.rumble.me/sdk/latest/rumble-sdk.min.js', 'RumbleSDK', 
        '986a080e-4307-4a1e-8c73-72dbbeb07ede', true);
    </script>
3. Initialize and Start Using It!
---------

Use [RumbleSDK.initialize](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.html#.initialize) to initialize Rumble SDK within your app.