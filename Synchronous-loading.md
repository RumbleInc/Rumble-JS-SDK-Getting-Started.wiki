###Synchronous loading

Rumble JS SDK have no external dependencies. Just include one javascript file to use the SDK. 
Choose one of the next approaches:

##### Tag `<script>` in browser #####

Paste the following code before the closing `</head>` tag. 

    <script type="text/javascript" src="//path/to/rumble-sdk.latest.min.js"></script>
    <script type="text/javascript">
        RumbleSDK.initialize({appID: '<rumble-app-id>'});
    </script>
    // use RumbleSDK in global scope

##### AMD (e.g. requirejs, webpack) #####

    requirejs(['./rumble-sdk.latest.min'], function(RumbleSDK) {
        RumbleSDK.initialize({appID: '<rumble-app-id>'});
    });

##### CommonJS (e.g. browserify, webpack, node.js) #####

    var RumbleSDK = require('./rumble-sdk.latest.min');
    RumbleSDK.initialize({appID: '<rumble-app-id>'});

<u>Note:</u> replace **rumble-app-id** with valid account id.  To get one [Contact Rumble for further assistance](mailto:support@rumble.com)