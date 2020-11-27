Robotop is a pretty simple bot however there is some terminology that may not be that easy to beginners. This page is here to help with the meanings of these words and how you use them. Most of these are just Dynamic Responses however some others are just regular words.

For anyone who wants to add any words the syntax is:

```md
**Word**

_Meaning_

[OPTIONAL] > **Example**: _example_
```


***
**Dynamic Responses**

_A way to make custom commands return different things using variables encased with curly brackets_
***
**Error 002**

_A "Not An Number" error. Coined by Nerdopedia in the [r!math remastered](https://github.com/toxicscientist/Better-Robotop/blob/master/commands/math-remastered.yaml) custom command_
***
**Role Data Storage**

_Describes a way to store data using roles. Allows you to store 1 bit of binary data by giving the user a high role. This role can then later be read by Robotop allowing for data storage._
***
**Specific User Permissions**

_A system to prevent others from using a certain command. A version of it made by IxNoah can be found [here](https://github.com/toxicscientist/Better-Robotop/blob/master/tools/Specific%20User%20Permissions.yaml)_
***
**Yoink**

_To steal(or permanently take with permission) an item of interest_

> **Example**: _Can I yoink your custom command?_

***
**{Args}**

_The arguments that are put into a command. Entails anything put after the command._

> **Example**: _You just said {args}_
***
**{Test}**

_An incredibly versatile dynamic response that can be used to test whether 2 strings match. Acts like an If statement._

> **Example**: _{test|{args}|Robotop|That's me!|That's not me!}_
***
**{Var}**

_Another incredibly versatile dynamic response that can be used to store data temporarily within the command. Obviously acts like a variable_

> **Example**: _{var|LongSentence|This is long and I don't wanna type it over and over} {LongSentence} {LongSentence} {LongSentence}_
***