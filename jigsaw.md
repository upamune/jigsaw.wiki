Welcome to the jigsaw wiki!

## Bookmarklet

👇 Just drag and drop this onto your bookmark bar, and click it when you're on the Datadog Trace details page! 
Doing this will display the Trace JSON page.

<a href="javascript:(function()%7Bconst%20origin%20%3D%20window.location.origin%3B%0Aconst%20params%20%3D%20new%20URLSearchParams(window.location.search)%3B%0Aconst%20traceID%20%3D%20params.get('traceID')%3B%0Aconst%20traceURL%20%3D%20%60%24%7Borigin%7D%2Fapi%2Fv1%2Ftrace%2F%24%7BtraceID%7D%60%3B%0Awindow.open(traceURL%2C%20'_blank').focus()%3B%7D)()%3B">Open trace as JSON</a>

This is the code before minifying for the bookmarklet.

```js
const origin = window.location.origin;
const params = new URLSearchParams(window.location.search);
const traceID = params.get('traceID');
const traceURL = `${origin}/api/v1/trace/${traceID}`;
window.open(traceURL, '_blank').focus();
```