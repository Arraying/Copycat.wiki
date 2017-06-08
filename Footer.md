# Overview

This is used to set the footer of private messages sent by copycat. Footers are an additional custom message at the bottom of copycat's private messages sent through the [say](https://github.com/Arraying/Copycat/wiki/Say) command.

This is what the footer looks like in private messages:

![Example](http://i.imgur.com/mjGoPsa.png)

# Syntax

The syntax for the command is `copycat footer [new footer]`

## No Arguments

If no arguments are supplied, copycat will show the current footer.

![Example](http://i.imgur.com/DKP9kk7.png)

## Setting Footers

Supply an argument to set the footer. Sending `copycat footer This is a new footer!` would produce:

![Example](http://i.imgur.com/HHr87kZ.png)

If you do not wish to use a footer, it can be cleared by setting the footer as a new line ("\n"). Eg. `Copycat footer \n`.