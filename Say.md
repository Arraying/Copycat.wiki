Welcome to the say command documentation. Please note that this command is still under heavy development and there will be a lot more paramaters coming soon.

A very basic say command would be: `copycat say hello`.
This would return the following:

![Image](http://img.arraying.de/i/m3x1o1sgqz.png)

However, that's not it. Copycat can do much more than just to say a message. 
The parameters can be put anywhere in the command.
Here is a list of parameters it has:

Parameter | Permission | Description
--- | --- | ---
-d | None | Deletes the command message. 
-s | None | Executes the message silently.
-pm | Mention Everyone | Private messages a mention.
-pmid | Mention Everyone | Private messages a user using an ID.
-pmn | Mention Everyone | Private messages a user using a name.

Here is an in depth description of each parameter.

###-d###

This parameter deletes the original command message.

For example, doing `copycat say -d hello` would show:

![Image](http://img.arraying.de/i/ovl0dhcvku.png)

###-s###

This parameter executes a command silently, not telling that the command has been executed, and the only message will be in the channel it has sent the message to.

For example, doing `copycat say -s hello` whould show:

![Image](http://img.arraying.de/i/n8cm63si0k.png)

###-pm###

This parameter sends the message as a private message to the specified user.

For example, doing `copycat say -pm @Arraying hello` would show:

![Image](http://img.arraying.de/i/zh360b9njs.png)

![Image](http://img.arraying.de/i/ubap6rqfk2.png) 

###-pmid###

This parameter is identical to `-pm`, except for the fact it requires an ID and not a mention.

For example, doing `copycat say -pmid 115134128717955080 hello` would show:

![Image](http://img.arraying.de/i/oskp0ddm9s.png)

![Image](http://img.arraying.de/i/927925vyyr.png)

###-pmn###

This parameter is identical to `-pm`, as well, except for the fact it requires a username and not a mention. It sends the message to every user with that username (in the guild), ignoring cases.

For example, doing `copycat say -pmn Arraying hello` would show:

![Image](http://img.arraying.de/i/mackwmlpv0.png)

![Image](http://img.arraying.de/i/dpl6wv42lj.png)

There are many more parameters planned, and this page will be updated!

###Combining Parameters###

Combining parameters is currently possible, however, please be aware of the following:

`-pm` overrides `-pmid` which overrides `-pma`.