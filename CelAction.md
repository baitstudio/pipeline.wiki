CelAction integration is slightly different from Nuke and Maya.

**Publishing**

**_It is important that you save the scene before publishing!_**

When you try to publish a scene for the first time, please start by saving the scene to your desktop.

To publish the scene, go to "Output" > "Submit" > "Start...". You will be presented with the "Submit for Output" dialog, where the "Application" and "Parameters" have already been setup.

When you hit "Submit" you will be presented with security warning where you can just press "Run". A terminal and window called "Pyblish" will appear. In "Pyblish" you can see what you are publishing, which is the scene.

On the first publish the "Scene Path" validator will fail. Inspecting this, by clicking the arrow, will reveal where the expected path is supposed to be. Follow these steps to correct the failure;

1. Click the repair button and the current scene will be copied and the folder will open.
2. Open the copied scene, by taking the folder path, and open the scene in CelAction. Make sure this is the same session of CelAction.
3. Close down the "Pyblish" and terminal window.
4. Publish again, by going to "Output" > "Submit" > "Start...".

The "Scene Path" should now pass successfully. If it still fails, please post in https://baitstudio.slack.com/messages/support/

By default you will always submit renders. If you don't want to do this, and just publish you scene into Ftrack, you can toggle the "scene" under "render".

You will also render your scene with the levels split by default. To turn this off, please toggle the "Level Split" plugin under the "Extract" category.

**Version Up**

If you want to version up the scene file, then please save the scene, exit CelAction and switch the Ftrack task to "Pending Changes". Then relaunch the task.