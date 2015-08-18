#### Task Board
Task Board consists of columns and task cards.

[[images/task_board_overview.PNG]]

[[images/task_board_card.PNG]]

In you Task Board you are presented with 5 columns; "Available Tasks", "Not Started", "In Progress", "Review" and "Done". You can drag and drop tasks between columns depending on what stage they are at.

**Available Tasks**

This is all the tasks within a project. Please close this by clicking the X at the top.

**Not Started**

This is all the tasks assigned to you. There are two different types of tasks in this column; "Not Started" and "Pending Changes".

*Not Started* - New tasks not started by anyone.

*Pending Changes* - Tasks reviewed by a supervisor, that has notes on changes to make.

**In Progress**

This column is all the tasks you are working on, and haven't send on to a supervisor.

**Review**

When an image sequence has been processed on the farm, the task will appear in the "Review" column of your Task Board. The task will either have a status of "Artist Review" (orange) or "Render Failed" (red).

###### Artist Review

To review a rendered image sequence, you can click on the "DJV Viewer" action. This will prompt you for which component to view. This will launch DJV Viewer and load in the rendered image sequence.

###### Render Failed

To review what failed when rendering, open Deadline Monitor and investigate by right-clicking on the job, and select "View Job Reports". If the error messages doesn't make sense to you, grab your supervisor for help.

**Done**

When you have reviewed your rendered frames, or just completed a task, you can drop the task into the "Done" column. This will either send the task off to a supervisor to review, in which case the task will disappear from the "Done" column, or change the status to "Completed".


#### Launching
To start working on a task, you will need to launch a tool like Nuke or Maya from Ftrack with an action;
- Select a task, by double-clicking on a task card or selecting the task link.
- Display available actions, by selecting the "A" button in the top-right corner.
[[images/action_button.PNG]]
- Launch a tool, by selecting an action.
[[images/actions.PNG]]


##### Working on a Task
When you have launched your tool you will either open the latest work file if one exists, or the application, in this case Nuke, will open.

If you aren't presented with the latest work file, you will need to publish an initial first version. Please see "Publishing" for guidelines on this.

#### Versioning
You are not obligated to version up the files. When a task comes back from a supervisor review its status will be "Pending Changes", and the work file will already be versioned up.

If you choose to version up the work file, please use "File" > "Version Up".

#### Working with Assets
To work with assets published from other tasks, you can import them through "ftrack">"ImportAsset".

[[images/ftrack_import_asset.PNG]]

Here you see the different assets published from other tasks. Select an asset, and either "Import All" or pick which component to import. When importing scenes you'll find both the work file and the published file. Its highly recommended that you import the published file, as the work file might change and break your scene.

**INFORMATION: If an asset has lots of components, it might take a little while to update.**

##### Versioning Assets
If there are any new versions of an asset, you will get a notification when you open the scene.

[[images/ftrack_version_notification.PNG]]

To version up or down an imported asset, you can use the Asset Manager in the ftrack menu. Please read up on the Asset Manager for usage;

http://ftrack-connect-nuke.rtd.ftrack.com/en/latest/assets.html

#### Requesting Changes
If you import an asset from another task, and find that the asset needs changes made, then you can request changes. To request changes, please following these guidelines;

- Find the task the asset comes from in Ftrack.
 - If its on the same shot, you can easily find it, by selecting your task and go to "Related tasks".
 - Try searching in Ftrack with the search button in the top-right corner.
 - Grab a supervisor if you can't find the task.
- Make a note on the task about the changes you want.
- If the status is not "In Progress", please change the status to "Pending Changes".

#### Publishing
When you want to publish your work, either to send off to the render farm, send to your supervisor or saving a first version, you need to use the publishing tool "Pyblish". You can read more about Pyblish at; [www.pyblish.com](http://pyblish.com/)

You can find this in "File" > "Publish". You will initially get presented with the Pyblish UI.

[[images/pyblish.PNG]]

When you hit the publish button, the work file will go through a validation process to check that all settings are correct. If the box is green the check was passed, but if the box is red the check has failed.

When a check has failed you may get a spanner symbol called "Repair" button, which you can click to fix the problem. Not all checks can be fixed like that though. To check what went wrong in a check, you can click the arrow next to the name of the check, where you will be presented with the "Perspective" window.

[[images/pyblish_perspective.PNG]]

In Perspective you can find an error message, explaining what the problem is and how to fix it. You may have to click the arrow next to the message to expand for longer messages.

If you have any problems publishing please post in; https://baitstudio.slack.com/messages/support/

When you have fixed a check, either by clicking the Repair button or manually fixing it, you can reset and try publishing again.

When all checks are green and you are sending your work file off to render on the farm, the task in Ftrack will disappear from your Task Board.

#### Tools
Not all tools are integrated in the same way, so please read up on the tool you are using.

- [CelAction](https://github.com/baitstudio/pipeline-docs/wiki/CelAction)
- [Hiero](https://github.com/baitstudio/pipeline-docs/wiki/Hiero)