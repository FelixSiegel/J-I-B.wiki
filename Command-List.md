# Documentation of all Commands

## 1. Rule System

Command | Parameters | Description
------- | ------ | -----------
**/rules** |     | No additional arguments are needed, but attention, execute the command where the rules should be sent! When called, a modal appears, a text input window, where you can then write the title as well as the rules themselves. Markdown syntax like bold or italics are allowed. Smiley must be written with the format of Discord, so *name of smiley*, embedded in 2 `:` . After the rules are written and sent, it asks which role members should get once they have accepted the rules. Once a role is selected, the rules are sent along with a button to accept them. To define new rules, call this command again and the current ones will be overwritten.


**Here is a possible example with labeling of the elements:**

Call `/define_server_rules` and you will get window like this. Fill in whatever you want.

![image](https://user-images.githubusercontent.com/98593245/209398353-1bd4dd30-5d52-4369-80cc-1f52626b550b.png)

After sending, you get message like this:

![image](https://user-images.githubusercontent.com/98593245/209398538-23c00e58-9765-4a5f-b5c1-c4f90b9e544e.png)

Select role you want to give user who accepted to your rules. After choosing the final message will be sent:

![image](https://user-images.githubusercontent.com/98593245/209398642-c247438e-3fb3-4f3d-8db0-135eee1b8201.png)

## 2. General organization commands

Command | Parameters | Description
------- | ------ | -----------
**/kick** | `user` | Kicks the given user from the server
**/ban** | `user` `*reason*` | Bans the specified user from the server. A reason is **optional**, but recommended, because then the members know the reason and can change their behavior or learn from their mistakes.
**/unban** | `user` | Removes ban from given user. If user isn't banned, nothing happens.
**/warn** | `user` `*reason*` | Warns a specific user with an optional reason. The warning message is sent to the channel from which the command was executed. The bot also stores and displays the total number of warnings of the user in the message.
**/msg_delete** | `*count*` | Delete last *count* messages in the channel. If count is not given it deletes the last message. If count is a invalid number, like 0 or lower, it will sends an error.
**/add_role** | `user` `role` | Adds the given role to the user. If given role has a higher warranty as bot has, it´s not possible to add the role to the user. If user already has the role, nothing happens.
**/remove_role** | `user` `role` | Removes the given role from the user. If given role has a higher warranty as bot has, it´s not possible to remove the role from the user. If user has not had the role, nothing happens.

## 3. Standard application commands for normally authorized server members

Command | Parameters | Description
------- | ------ | -----------
**/help** |  | Gives a multi-page list of commands with a short description of the effect and parameters (similar to this wiki page but less extensive). A link to this wiki is therefore also implemented in /help.
**/send** | `msg` | Sends the given message.
**/meme** |   | Sends Sends a random meme to the channel. Reddit API is used for generate memes from "memes"-Subreddit.