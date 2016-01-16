![](https://github.com/MrYsLab/xideco/blob/master/documentation/images/twitterBlock.png)

To demonstrate just how easy it is to add functionality to an existing Xideco system, let's add a "Twitter" block to Scratch and a Xideco Twitter Bridge to send out live tweets.

**Here is what we need to do:**

1. Add a custom Twitter block to Scratch.
1. Update the HTTP Bridge to accept data from the new Scratch block
1. Create a unique Xideco Twitter protocol message that will be sent to the Xideco Router
1. Test that Scratch to HTTP Bridge message is received by bridge and a message is prepared to be sent to router. 
1. Create a new bridge, called the Twitter Bridge that subscribes to the new protocol message.
1. Create a Tweet in Scratch and verify that it is actually sent.

**1. Add a custom Twitter block to Scratch**

Scratch extension blocks are described in a special JSON file. The details of creating such a file can be found [here](http://wiki.scratch.mit.edu/w/images/ExtensionsDoc.HTTP-9-11.pdf).

To add the custom block shown above, the following lines of code were added to [m_s2aio.s2e] (https://github.com/MrYsLab/xideco/blob/master/xideco/data_files/scratch_files/extensions/m_s2aio.s2e):

```
      [   "",
            "Enter Your Tweet: %s",
            "tweet",
            "Hello World"
        ],
```
A block is described as follows:

The first line describes the block type. " " = A command block, rectangular in shape.

The next line describes the static text of the block ("Enter your Tweet:") and an input field specifier, "%s". The %s will create a text input field within the block.

The third line containing "tweet", specifies the command value that Scratch will attach to the HTTP GET message it generates when the block executes.

The next line, "Hello World" is the default text contained in the block when it initially appears on the screen.

Using the updated [extension description file](https://github.com/MrYsLab/xideco/blob/master/experiments/xideco_tweeter/scratch_tweeter.s2e), a project file was created and can be found [here](https://github.com/MrYsLab/xideco/blob/master/experiments/xideco_tweeter/scratch_tweeter.sb2).

If you save the project file and load it into Scratch using File/Load in the Scratch editor, you should see the new Tweet block at the bottom of the block stack.

**2. Update the HTTP Bridge to accept data from the new Scratch block**

The HTTP Bridge contains an instance of an [aiohttp](http://aiohttp.readthedocs.org/en/stable/) HTTP server. It receives and parses the HTTP GET requests from Scratch, so we need to update the HTTP Bridge to process the "tweet" command.

To do so we add a dispatch entry into the HTTP Bridge:

```
app.router.add_route('GET', '/tweet/{message}', self.tweet)
```
**3. Create a unique Xideco Twitter protocol message that will be sent to the Xideco Router**

To process a "tweet" command we need to add a new method that we specified in the line above.

```
    async def tweet(self, request):
        """
        Create a tweet command message
        :param request: command and data from GET request
        :return: HTTP response
        """
        # retrieve the users tweet text  from the GET request
        message = request.match_info.get('message')

        # print the message for debug purposes
        print(message)

        # create a msgpack message for the text
        command_msg = umsgpack.packb({u"message":message})

        # Use the pseudo board 100 for message envelope and send the message to the router
        await self.send_command_to_router("100", command_msg)
        return web.Response(body="ok".encode('utf-8'))
```

You can find an updated HTTP Bridge file, called xihbt.py, [here](https://github.com/MrYsLab/xideco/blob/master/experiments/xideco_tweeter/xihbt.py).

**4. Test that Scratch to HTTP Bridge message is received by bridge and a message is prepared to be sent to router.**

Start up the modified HTTP Bridge called xihbt.py and load the modified Scratch project into Scratch.

Click on the Twee block. You should see "Hello World" appear the xibht.py console window.

**5. Create a new bridge, called the Twitter Bridge that subscribes to the new protocol message.**

A new file called xitwitter_bridge.py to receive the twitter generation message from the Xideco Router. Here is the code for this new bridge, and you can find a copy of it [here](https://github.com/MrYsLab/xideco/blob/master/experiments/xideco_tweeter/xitwitter_bridge.py).

