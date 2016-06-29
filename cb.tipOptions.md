cb.tipOptions(func)
==================

This function is only available to apps, not bots.

When users send a tip, present them with a list of messages to send with
their tip. These messages can be received and processed later by [[cb.onTip]].

Example Code
------------
```javascript
cb.tipOptions(function(user) {
    return {options:[{label: 'choice1'}, {label: 'choice2'},  {label: 'choice3'}],
            label:"Select a choice:"};
});
```

When a tip is received, the object will look like this:
```text
{u'to_user': u'testuser', u'amount': 5, u'message': u'choice1',
         u'from_user': u'testuser2'}
```

Disabling tip options
---------------------
If you no longer wish to display custom tip options and would prefer the user
type his own message, simply return nothing.

```javascript
cb.tipOptions(function(user) {
    // If we determine we want to show no custom tip options, do this . . .
    return;
});
```

-----------------------------
#### [Disqus Comments](https://disqus.com/embed/comments/?base=default&version=4da460f0526b0a9d10229841b9e13ea9&f=chaturbateapps&t_u=http%3A%2F%2Fchaturbate.com%2Fapps%2Fdocs%2Fapi%2Fcb.tipOptions.html&t_d=cb.tipOptions(func)%20%E2%80%94%20Apps%201.0%20documentation&t_t=cb.tipOptions(func)%20%E2%80%94%20Apps%201.0%20documentation&s_o=desc#) ####