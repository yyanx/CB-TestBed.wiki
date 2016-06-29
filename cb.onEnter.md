cb.onEnter(func)
==================

Receive a notification when a registered member enters the room. The ``func``
argument should be a function that receives 1 argument itself, ``user``.

These fields are available:

* user: user who entered the room
* in_fanclub: is the user in the broadcaster's fan club
* has_tokens: does the user have at least 1 token
* is_mod: is the user a moderator
* tipped_recently: is the user a "dark blue"?
* tipped_alot_recently: is the user a "purple"?
* tipped_tons_recently: is the user a "dark purple"?
* gender: "m" (male), "f" (female), "s" (trans), or "c" (couple)

Example Usage
-------------
```javascript
cb.onEnter(function(user) {
    cb.chatNotice('Welcome ' + user['user'] + '!');
});
```

Example Output
--------------
```text
Notice: Welcome testuser!
Notice: {u'user': u'testuser', u'in_fanclub': False,
         u'has_tokens': False, u'is_mod': False,
         u'gender': u'm', u'tipped_recently': True}
```

-----------------------------
#### [Disqus Comments](https://disqus.com/embed/comments/?base=default&version=4da460f0526b0a9d10229841b9e13ea9&f=chaturbateapps&t_u=http%3A%2F%2Fchaturbate.com%2Fapps%2Fdocs%2Fapi%2Fcb.onEnter.html&t_d=cb.onEnter(func)%20%E2%80%94%20Apps%201.0%20documentation&t_t=cb.onEnter(func)%20%E2%80%94%20Apps%201.0%20documentation&s_o=desc#) ####