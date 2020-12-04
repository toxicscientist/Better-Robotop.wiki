Easy fixes for most problems(This even works with commands that aren't related to Better Robotop). If you still have any more problems with Better Robotop, start a issue, you might have just found a bug. Anyway, to the fixes

### 1) Bracket Alignment

A common issue with custom commands is unaligned curly brackets when using dynamic responses. If you notice that Robotop is ending their custom command responses with "}" without you wanting it to, it means you added too many closing curly brackets to your command. More than what was necessary. Same thing with the other opening curly bracket.

### 2) Spoilers

Due to a bug with custom commands, spoilers don't really work when put into dynamic responses. Robotop reads them as part of the dynamic response and that causes some weird behaviour. For now, just don't use spoilers with in dynamic responses. Spoilers outside dynamic responses are fine(eg.: `never gonna ||{choose|give you up|let you down}||`).

### 3) Permission Problems

If you are using the "run command" area, you might run into a problem where a user doesn't have the right permissions to use a certain command. Some commands that have this problem include:

- `r!addxp`: Requires "Manage Server" permissions
- `r!emoji`: Requires "Manage Emojis" permissions except for `r!e view` and `r!e find`
- `r!recolor`: Requires "Manage Roles" permissions

_Note: It isn't recommended that you give users permissions just for certain commands. "Manage Server" and "Manage Roles" can seriously break a server if given to the wrong people. Be careful._

### 4) Forgetting `{args}`

It's a basic mistake that even the best of us make. `{args}` is the backbone of any command that takes user input and forgetting it pretty much breaks all commands. The fix is simple, add `{args}` wherever you need user input. `{Args}` is pretty versatile too(See [Dynamic Responses](https://robotop.xyz/customcommands/dynamic)) so make sure you're using the right version of it

### 5) Embeds and variables

Embeds and variables don't work together. In fact, embeds and most things don't work together. Embeds are always executed first when the command is triggered so like spoilers, it cause some really weird behaviour. If none of the things above apply to you and you have an embed in your command, the embed is most likely the issue and you have to remove it... sorry.

### 6) Dynamic Responses in the "Post Image" section

What it says on the tin. The Post Image section of custom commands doesn't accept Dynamic Responses so you can't use them there. This is less of an issue and probably just an oversight but it's still helpful either way...

### 7) Don't use the [Canary](https://github.com/toxicscientist/Better-Robotop/tree/Canary) version

This doesn't need to be too long but if you're using the Canary version, expect bugs. Just make an issue and wait until the command reaches a stable version.

### 8) Make sure your variable isn't already a Dynamic Response

If you have a variable named `{rng}` or `{username}` then you have to write it out as `{var|username}` otherwise Robotop will treat it as if you are actually looking for someone's username.

### 9) Something else entirely

I'm not omniscient. I don't know every possible problem that could happen when using custom commands. If you have tried all this and your command still isn't working, open a new issue and tell us what's wrong(or for a faster response, use the [Official Robotop Discord Server](https://discord.gg/qjCfDqbQ3Z))