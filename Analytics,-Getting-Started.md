This document details the process of integrating the Rumble SDK with your JavaScript (server or browser) application. 
If you have any questions, don't hesitate to email us at [support@rumble.com](mailto:support@rumble.com)

Getting started
===============

1. Download
-----------

Just use one of the next approaches.

### Standalone ###

Download SDK script file and put it in your assets directory on your web-server.

### CDN ###

Just use next link: *TODO: CDN URL*

### NPM ###

Run in the command line:

    npm install rumble-js-sdk

2. Include
----------

Rumble JS SDK haven't any external dependency. You can just include one javascript file and use the SDK. 
Just choose one of the next approaches. 

### Tag `<script>` in browser ###

Paste the following code before the closing `</head>` tag. 

    <script type="text/javascript" src="//path/to/rumble-sdk.latest.min.js"></script>
    <script type="text/javascript">
        RumbleSDK.initialize({appID: 361});
    </script>
    // use RumbleSDK in global scope

### AMD (e.g. requirejs, webpack) ###

    requirejs(["rumble-js-sdk"], function(RumbleSDK) {
        RumbleSDK.initialize({appID: 361});
    });

### CommonJS (e.g. browserify, webpack, node.js) ###

    var RumbleSDK = require('rumble-js-sdk');
    RumbleSDK.initialize({appID: 361});