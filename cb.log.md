cb.log(message)
==================

Adds a debug message to the chat. These log messages are broadcast to the
chat room, but you must enable debug mode to see them.

To enable or disable debug mode, type ``/debug`` into chat.

Example Usage
-------------
App source code:
```javascript
cb.onMessage(function(msg) {
    cb.log(msg);
});
```

Output in chat:
```text
Debug: {u'c': u'#494949', u'm': u'hello', u'user': u'testuser',
        u'f': u'default'}
```

-----------------------------
#### [Disqus Comments](https://disqus.com/embed/comments/?base=default&version=4da460f0526b0a9d10229841b9e13ea9&f=chaturbateapps&t_u=http%3A%2F%2Fchaturbate.com%2Fapps%2Fdocs%2Fapi%2Fcb.log.html&t_d=cb.log(message)%20%E2%80%94%20Apps%201.0%20documentation&t_t=cb.log(message)%20%E2%80%94%20Apps%201.0%20documentation&s_o=desc#) ####