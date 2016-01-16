![](https://github.com/MrYsLab/xideco/blob/master/documentation/images/twitterBlock.png)

To demonstrate just how easy it is to add functionality to an existing Xideco system, let's add a "Twitter" block to Scratch and a Xideco Twitter Bridge to send out live tweets.

**Here is what we need to do:**

1. Add a custom Twitter block to Scratch.
1. Update the HTTP Bridge to accept data from the new Scratch block
1. Create a unique Xideco Twitter protocol message that will be sent to the Xideco Router
1. Create a new bridge, called the Twitter Bridge to subscribe to the new protocol message and when received, send out a live tweet.

**Add a custom Twitter block to Scratch**

A Scratch 2.0 Off-Line HTTP extension is described in a JSON file. I am going to identify what I needed to add into an existing extension specification file, to create the new block. If you are interested in learning how create your own extension description,  the details for doing so may be found [here](http://wiki.scratch.mit.edu/w/images/ExtensionsDoc.HTTP-9-11.pdf).

I am not going to go into the details of creating a new extension. You can 