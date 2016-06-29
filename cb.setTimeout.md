cb.setTimeout(func, msecs)
==================

Example Code
------------
This example will print "hello world" in the chat every 10 seconds.
```javascript
function callme() {
    cb.chatNotice("hello world");
    cb.setTimeout(callme, 10000)
}
cb.setTimeout(callme, 10000)
```

-----------------------------
#### [Disqus Comments](https://disqus.com/embed/comments/?base=default&version=4da460f0526b0a9d10229841b9e13ea9&f=chaturbateapps&t_u=http%3A%2F%2Fchaturbate.com%2Fapps%2Fdocs%2Fapi%2Fcb.setTimeout.html&t_d=cb.setTimeout(func%2C%20msecs)%20%E2%80%94%20Apps%201.0%20documentation&t_t=cb.setTimeout(func%2C%20msecs)%20%E2%80%94%20Apps%201.0%20documentation&s_o=desc#) ####