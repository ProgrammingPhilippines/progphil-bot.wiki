# ProgPH Bot Commands
Bracket meanings:
```
<> - required
[] - optional
```

### Announcements

/announce

```
/announce <channel> [photo=None] [mention=None]

Sends an announcement to a specified channel.
If the `mention` parameter is used, you will have to format your announcement with any of the following tags:
-------------------------------
$user - Users
$role - Roles
$channel - Any kind of channel
@everyone - To mention everyone
-------------------------------
Example:

"Hello everyone, please check out $channel"

Then after you submit your modal, you'll get prompted to choose the roles/members/channels you want to mention. For the command to work properly as intended, only select the correct number of tags written in your announcement modal.
Based on the example above, you should only pick the correct amount of channels  and it'll get automatically converted to a discord channel mention.
You can have more than 1 type of tag if you wish.
```

<br/>
/shout

```
/shout <channel> <message>

Sends a one line announcement to the specified channel.
```