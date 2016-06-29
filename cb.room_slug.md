cb.room_slug
==================

A variable that contains the name of the current room.

This can be used to determine if a message is being sent by the broadcaster.

```javascript
if (msg['user'] == cb.room_slug) {
    cb.chatNotice("Message sent by broadcaster")
}
```

-----------------------------
#### [Disqus Comments](https://disqus.com/embed/comments/?base=default&version=4da460f0526b0a9d10229841b9e13ea9&f=chaturbateapps&t_u=http%3A%2F%2Fchaturbate.com%2Fapps%2Fdocs%2Fapi%2Fcb.room_slug.html&t_d=cb.room_slug%20%E2%80%94%20Apps%201.0%20documentation&t_t=cb.room_slug%20%E2%80%94%20Apps%201.0%20documentation&s_o=desc#) ####