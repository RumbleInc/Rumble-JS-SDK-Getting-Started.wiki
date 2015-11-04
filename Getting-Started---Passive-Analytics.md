
In order to improve performance in passive analytics mode, use the Async loading approach.<br/>
(Read more about passive analytics mode here [Analytics Home](Analytics))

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
Paste the following code before the closing `</body>` tag.

    <script type="text/javascript">
    (function(r, u, m, b, l, e, s, d, k) {
        s = u.createElement('script'); s.onload = s.onreadystatechange = function() {
        if (!k && (!this.readyState || this.readyState === 'loaded' || this.readyState === 'complete')) {
        k = 1; r[b].initialize({appID: l, isProduction: e}); }};
        s.async = 1; s.src = m; d = u.getElementsByTagName('script')[0];
        d ? d.parentNode.insertBefore(s, d) : (u.getElementsByTagName('head')[0]).appendChild(s);
    })(window, document, 'http://cdn.rumble.me/sdk/latest/rumble-sdk.min.js', 'RumbleSDK', 
        '<rumble-api-key>', true);
    </script>

<u>Note:</u> replace <**rumble-api-key**> with valid account id.<br/>To get one [Contact Rumble for further assistance](mailto:support@rumble.com)


3. Initialize and Start Using It!
---------

Use [RumbleSDK.initialize](http://rumbleinc.github.io/Rumble-JS-SDK/RumbleSDK.html#.initialize) to initialize Rumble SDK within your app.