CelAction integration is slightly different from Nuke and Maya.

**Open**

When launching CelAction from Ftrack for the first time, you will open an existing scene file.

**Publishing**

**_It is important that you save the scene before publishing!_**

When you try to publish a scene for the first time, please start by saving the scene to your desktop.

To publish the scene, go to "Output" > "Submit" > "Start...". You will be presented with the "Submit for Output" dialog, where the "Application" and "Parameters" have already been setup.

When you hit "Submit" you will be presented with security warning where you can just press "Run". A terminal and window called "Pyblish" will appear. In "Pyblish" you can see what you are publishing, which is the scene.

By default you will always submit renders. If you don't want to do this, and just publish you scene into Ftrack, you can toggle the "scene" under "render".

**Version Up**

If you want to version up the scene file, then please save the scene, exit CelAction and switch the Ftrack task to "Pending Changes". Then relaunch the task.
