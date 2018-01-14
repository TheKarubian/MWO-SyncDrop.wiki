This is the FAQ section of the wiki. It contains frequently asked questions (hence the name), and also a trouble shooting section with solutions for problems that are not bug in the script, and work-arounds for issues not fixed yet from within the script.

# Trouble Shooting
This section contains frequent problems, people may or will run into, and their possible solutions / workarounds

## The messages from the bot are coming in slowly, with arbitrary long wait times in between.
### What's happening and why?
This issue comes up when you have the checkbox "Always use both chat systems" activated, but you don't have discord configured. It may also occurr if you have discord configured correctly, though I have no feedback on that one, yet.
The reason for this issue is not directly in the script, it's in how the bot handles script-requests to send something to a chat system. The script is written so that is supports either or both chat systems, twitch and or discord, depending 
* on where the !syncdrop command originated from
* the checkbox mentioned above.
When the checkbox is ticked, no matter where the command originated from, the script will send each message to both chat-systems. The script has no way to know if you have a discord configured or not, or if you are connected to discord properly. So it will always request the sending of the message. The Bot, getting the request to send something to discord, checks whether there is a discord configured and a connection established - and then sends the message to discord. However, if there is no connection, or no discord configured, it will still take time to figure that out, and only then the call returns to the script. This brings an unknown delay into the script, and that's what you'll see. 
### The Solution
The solution is to untick the checkbox, so that the script doesn't try to force-send everything to both chat-systems. You can always re-enable it, if you decide to configure your discord connection later, just be aware that the delay might come back.