# MyPronounBot

**MyPronounBot** allows a user to set their pronouns (attached to the user's nickname).

## Prerequisites

 * Python 3.9+
 * discord.py 1.7.2+
 * python-dotenv 0.14.0+
 * reactionmenu 1.0.9.dev

## Summary

MyPronounBot is very simple to use. It has four commands:

`!mypronoun help` - Prints the help message that explains how to set pronouns and the bot Discord server link

`!mypronoun is [pronoun]` - Changes the nickname of the user to add their pronouns in parentheses to the end; multiple pronouns can be added, separated by spaces

`!mypronoun list` - Displays a paginated list of the recognized pronouns

`!mypronoun howto [pronoun]` - Displays an example sentence using the pronoun as usage guidance

It uses a hard-coded list of pronouns to verify that the user is not entering nonsense. Requests for additions to the list can be made at the bot Discord server.

A *.env* file with the necessary Discord bot configuration should be placed in the directory from which the bot is invoked.

This manual assumes you have access to the MyPronounBot app configuration and the appropriate privileges on a Discord server, or that you know how to configure your own. If you do not know how to set this up, consult Discord's [Developer docs](https://discord.com/developers/docs/intro).

## Server Configuration

In order for MyPronounBot to manage user pronouns, its role must be placed above all user roles on the Role list in the Server Settings. Please note that MyPronounBot cannot set the Server Owner's pronouns due to the way Discord nickname permissions work with Server Owners. However, it will return the `/nick` command to change your pronouns, so you just have to copy-paste into the message box.