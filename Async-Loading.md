
In order to improve performance in passive analytics mode, use the Async loading approach.<br/>
(Read more about passive analytics mode here [Analytics Home](Analytics))

Paste the following code before the closing `</body>` tag.

    <script type="text/javascript">
    (function(r, u, m, b, l, e, s, d, k) {
        s = u.createElement('script'); s.onload = s.onreadystatechange = function() {
        if (!k && (!this.readyState || this.readyState === 'loaded' || this.readyState === 'complete')) {
        k = 1; r[b].initialize({appID: l, isProduction: e}); }};
        s.async = 1; s.src = m; d = u.getElementsByTagName('script')[0];
        d ? d.parentNode.insertBefore(s, d) : (u.getElementsByTagName('head')[0]).appendChild(s);
    })(window, document, 'http://cdn.rumble.me/sdk/latest/rumble-sdk.min.js', 'RumbleSDK', 
        '<rumble-app-id>', true);
    </script>

<u>Note:</u> replace **rumble-app-id** with valid account id.  To get one [Contact Rumble for further assistance](mailto:support@rumble.com)