After Effects integration is slightly different from Nuke and Maya.

**Open**

When launching After Effects from Ftrack for the first time, you will open an existing scene file.

If you have previous worked on scene file, you are encouraged to import that into the opened file, and publish.

**Publishing**

To publish the scene, go to "File" > "Scripts" > "Publish.jsx".

You will be presented with a security warning where you can just press "Run". A terminal and window called "Pyblish" will appear. In "Pyblish" you can see what you are publishing, which is the scene and what is in the render queue.

By default you will always submit renders. If you don't want to do this, and just publish you scene into Ftrack, you can toggle the items under "render".



**Saving**

Saving the scene will continue to overwrite to same file, as "Auto Versioning" is turned off.

If you want to version up the scene file, then please save the scene, exit CelAction and switch the Ftrack task to "Pending Changes". Then relaunch the task.
