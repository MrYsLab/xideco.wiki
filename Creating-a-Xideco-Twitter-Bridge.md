![](https://github.com/MrYsLab/xideco/blob/master/documentation/images/twitterBlock.png)

To demonstrate just how easy it is to add functionality to an existing Xideco system, let's add a "Twitter" block to Scratch and a Xideco Twitter Bridge to send out live tweets.

**Here is what we need to do:**

1. Add a custom Twitter block to Scratch.
1. Update the HTTP Bridge to accept data from the new Scratch block
1. Create a unique Xideco Twitter protocol message that will be sent to the Xideco Router
1. Create a new bridge, called the Twitter Bridge to subscribe to the new protocol message and when received, send out a live tweet.

**Add a custom Twitter block to Scratch**

Scratch extension blocks are described in a special JSON file. The details of creating such a file can be found [here](http://wiki.scratch.mit.edu/w/images/ExtensionsDoc.HTTP-9-11.pdf).

To add the custom block shown above, the following lines of code were added to [m_s2aio.s2e] (https://github.com/MrYsLab/xideco/blob/master/xideco/data_files/scratch_files/extensions/m_s2aio.s2e):

```
      [   "",
            "Enter Your Tweet: %s",
            "tweet",
            "Hello World"
        ],
```

Using the updated [extension description file](https://github.com/MrYsLab/xideco/blob/master/experiments/xideco_tweeter/scratch_tweeter.s2e), a project file was created and can be found [here](https://github.com/MrYsLab/xideco/blob/master/experiments/xideco_tweeter/scratch_tweeter.sb2).

If you save the project file and load it into Scratch using File/Load in the Scratch editor, you should see the new Tweet block at the bottom of the block stack.

