cb.onDrawPanel(func)
==================

This function is only available to apps, not bots.

Return data needed to display the info panel for a user. The ``func``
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

The return value is a key-value set with a ``template`` key. Depending on the
template chosen, additional keys should be passed in. For more information,
see [Available Templates](#available-templates)

Available Templates
-------------------
These are the supported templates with examples of how to use them.

### 3_rows_of_labels
```javascript
/* Layout is roughly
    {row1_label}: {row1_value}
    {row2_label}: {row2_value}
    {row3_label}: {row3_value}
*/
cb.onDrawPanel(function(user) {
    return {
        'template': '3_rows_of_labels',
        'row1_label': 'Tip Received / Goal :',
        'row1_value': '0',
        'row2_label': 'Highest Tip:',
        'row2_value': user['user'],
        'row3_label': 'Latest Tip Received:',
        'row3_value': '0'
    };
});
```

### 3_rows_11_21_31
```javascript
/* Layout is roughly
    {row1_value}
    {row2_value}
    {row3_value}
*/

cb.onDrawPanel(function(user) {
    return {
        'template': '3_rows_11_21_31',
        'row1_value': '0',
        'row2_value': user['user'],
        'row3_value': '0'
    };
});
```

### 3_rows_12_21_31
```javascript
/* Layout is roughly
    {row1_label}: {row1_value}
    {row2_value}
    {row3_value}
*/

cb.onDrawPanel(function(user) {
    return {
        'template': '3_rows_12_21_31',
        'row1_label': 'Tip Received / Goal :',
        'row1_value': '0',
        'row2_value': user['user'],
        'row3_value': '0'
    };
});
```

### 3_rows_12_22_31
```javascript
/* Layout is roughly
    {row1_label}: {row1_value}
    {row2_label}: {row2_value}
    {row3_value}
*/

cb.onDrawPanel(function(user) {
    return {
        'template': '3_rows_12_22_31',
        'row1_label': 'Tip Received / Goal :',
        'row1_value': '0',
        'row2_label': 'Highest Tip:',
        'row2_value': user['user'],
        'row3_value': '0'
    };
});
```

Additional templates
--------------------
If nothing here works for you, please email support and request an additional
template to suit your needs. Let us know what you're looking for and we'll try
to accommodate you.

-----------------------------
#### [Disqus Comments](https://disqus.com/embed/comments/?base=default&version=4da460f0526b0a9d10229841b9e13ea9&f=chaturbateapps&t_u=http%3A%2F%2Fchaturbate.com%2Fapps%2Fdocs%2Fapi%2Fcb.onDrawPanel.html&t_d=cb.onDrawPanel(func)%20%E2%80%94%20Apps%201.0%20documentation&t_t=cb.onDrawPanel(func)%20%E2%80%94%20Apps%201.0%20documentation&s_o=desc#) ####