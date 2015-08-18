**Open**

You can launch Hiero from any task, similar to all other applications. But you are encouraged to make an ```editing``` task, on either a sequence or episode.

**Publishing**

The workflow in Hiero is to tag track items and video tracks. When launching from Ftrack you will have some additional tags in "Window" > "Tags".

You can either tag an individual track item, or an entire video track. If you tag a video track, all the track items in the video track will be adding for publishing. You can also mix by tagging a video track and then tag individual track items with a different tag.

The currently available tags are;

- ```ftrack```

This tag will create the shot in Ftrack.

If you are launching Hiero from a task that has a sequence, you will only be able to publish shots to that sequence.

If you are launching Hiero from a task without a sequence, you can create and assign the shots to a sequence in two ways;

1. Name your shots similar to "sq001sh010", and the first part of the shot name will be picked up as the sequence name, which in this case is "sq001". You can have anything before the shot name, and it will be picked up as the sequence name "blablash010", but for anything beyond sequence numbering (ei. "sq001", "sq002"), you are probably better off with the second method.
2. Name your shots similar to "sh010", and the sequence name will be picked from the name of the sequence in Hiero.


- ```transcode_png```

This tag will transcode the shot to PNGs. It will submit a job to the render farm, where you can monitor the progress. Here you can also see where it outputs the image sequence to.

If you have tagged the shots for ftrack as well, the image sequence will be publish to Ftrack as a "transcode" version on the shot.
