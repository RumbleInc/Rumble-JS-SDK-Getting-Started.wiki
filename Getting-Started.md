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