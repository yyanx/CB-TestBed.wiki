cb.onTip(func)
==================

Receive a notification when a tip is sent. The ``func`` argument should be
a function that receives 1 argument itself, ``tip``.

These fields are available:

* amount: amount of tip
* message: message in tip
* to_user: user who received tip
* from_user: user who sent tip
* from_user_in_fanclub: is the user in the broadcasters fan club
* from_user_has_tokens: does the user have at least 1 token
* from_user_is_mod: is the user a moderator
* from_user_tipped_recently: is the user a "dark blue"?
* from_user_tipped_alot_recently: is the user a "purple"?
* from_user_tipped_tons_recently: is the user a "dark purple"?
* from_user_gender: "m" (male), "f" (female), "s" (trans), or "c" (couple)

Example Usage
-------------
```javascript
var total_tipped = 0;
cb.onTip(function (tip) {
    total_tipped += parseInt(tip['amount'])
    cb.chatNotice("Total Tipped: " + total_tipped);
    cb.chatNotice(tip);
});
```

Example Output
--------------
```text
Notice: Total Tipped: 5
Notice: {u'to_user': u'testuser', u'amount': 5, u'message': u'',
         u'from_user': u'testuser2', u'from_user_in_fanclub': False,
         u'from_user_has_tokens': False, u'from_user_is_mod': False,
         u'from_user_gender': u'm', u'from_user_tipped_recently': True}
```

-----------------------------
#### [Disqus Comments](https://disqus.com/embed/comments/?base=default&version=4da460f0526b0a9d10229841b9e13ea9&f=chaturbateapps&t_u=http%3A%2F%2Fchaturbate.com%2Fapps%2Fdocs%2Fapi%2Fcb.onTip.html&t_d=cb.onTip(func)%20%E2%80%94%20Apps%201.0%20documentation&t_t=cb.onTip(func)%20%E2%80%94%20Apps%201.0%20documentation&s_o=desc#) ####