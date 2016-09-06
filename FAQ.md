# I am not a programmer, do I need to know C++?
While it always helps, there are plenty of hooks for Blueprints, so you should be able to use all features without ever needing to open the C++ code. You can create new items, weapons, actions and functionality using only Blueprints.

# Is the kit compatible with the asset pack / plugin XY?
Maybe. The kit mainly utilizes a custom character, player controller and movement component class. As long as your base classes can be extended from them it should work. Otherwise the kit offers a lot of new classes that should not interfere with any others. They are all prefixed with AdvKit to avoid name collisions. No guarantee though, I cannot test everything.

# Does the kit support Virtual Reality?
There is no official support but for the most part it should also not interfere with VR. The wall walking features will not be usable with VR, but apart from that the camera system should still work with a HMD device. Some users have integrated it already. I however cannot test with a VR device so there will be no official support.

# Can I use the kit with Android / iOS?
The kit successfully builds for Android. This is where the testing for mobile ends however. There is no control setup or demo content tailored for mobile devices.

# I see your wall walking working like this, but will it work like that?
The character has some flags for automatically adjusting its orientation to a floor, but you can turn all of that off and simply set a gravitation direction vector, so it should work with any type of setup you intend to do (e.g. ring world, planetoid, or magnetic pads/boots).

# Will you implement mechanic / weapon XY?
Some new mechanics are on the TODO list, but I cannot fulfill every request. The current way of doing things always involved interchanging periods of making new content and then of waterproofing that content. In GitHub customers will be able to see the set milestones and features that come with them.

# I only need part XY can I just buy that?
Sorry at the moment it's all or nothing. I intend to split the kit in the future, but I currently do not have the time required to manage and maintain multiple separate products.