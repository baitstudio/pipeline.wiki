After Effects integration is slightly different from Nuke and Maya.

**Open**

When launching After Effects from Ftrack for the first time, you will open an existing scene file.

If you have previous worked on scene file, you are encouraged to import that into the opened file, and publish.

**Publishing**

To publish the scene, go to "File" > "Scripts" > "Publish.jsx".

You will be presented with a security warning where you can just press "Run". A terminal and window called "Pyblish" will appear. In "Pyblish" you can see what you are publishing, which is the scene and what is in the render queue.

By default you will always submit renders. If you don't want to do this, and just publish you scene into Ftrack, you can toggle the items under "render".

You do not need to specify an output path for the renders in the render queue. Currently we are only support rendering to PNGs, EXRs and MOVs, and if one of the items in the render queue doesn't output to either of those two formats, the validation will fail.
You can choose between rendering locally or on the farm, by toggling the "Render Local" and "Render Farm" plugin.

When the validation fails, you will need to close the "Pyblish" and terminal window, make the necessary changes, then hit "Publish.jsx" again. The reset button does not work for this integration.

**Version Up**

If you want to version up the work scene, you should follow the naming convention established when opening After Effects. Incrementing the number after "v", and keeping the number padding ei. "sh010.animation.v001.aep" > "sh010.animation.v002.aep".

You do not need to version up when receiving a scene back from "Supervisor Review", as this happens in the background.