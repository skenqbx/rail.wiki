
### require.abort()

On a call to `request.abort()` three different scenarios exist;

 - node.js 0.10 emits error event
 - node.js 0.12 silently aborts
 - io.js 1.x emits abort event.