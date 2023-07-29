Welcome to the jigsaw wiki!

## Bookmarklet

👇 Just drag and drop this onto your bookmark bar, and click it when you're on the Datadog Trace details page! 
Doing this will display the Trace JSON page.

[Open trace as JSON]()

```js
const origin = window.location.origin;
const params = new URLSearchParams(window.location.search);
const traceID = params.get('traceID');
const traceURL = `${origin}/api/v1/trace/${traceID}`;
window.open(traceURL, '_blank').focus();
```