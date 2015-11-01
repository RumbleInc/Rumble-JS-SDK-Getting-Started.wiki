###Synchronous loading
Synchronous loading can be used for integrating all Rumble SDK libraries.<br/>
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
