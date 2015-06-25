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

**Artist Review**

To review a rendered image sequence, you can click on the "DJV Viewer" action. This will prompt you for which component to view. Unless otherwise instructed, you can choose the "main" component. This will launch DJV Viewer and load in the rendered image sequence.

**Render Failed**

To review what failed when rendering, open Deadline Monitor and investigate by right-clicking on the job, and select "View Job Reports". If the error messages doesn't make sense to you, grab your supervisor for help.

**Done**

When you have reviewed you rendered frames, or just completed a task, you can drop the task into the "Done" column. This will either send the task off to a supervisor to review, in which case the task will disappear from the "Done" column, or change the status to "Completed".


#### Launching
To start working on a task, you will need to launch a tool like Nuke or Maya from Ftrack with an action;
- Select a task, by double-clicking on a task card or selecting the task name.
- Display available actions, by selecting the "A" button in the top-right corner.
[[images/action_button.PNG]]
- Launch a tool, by selecting an action.
[[images/actions.PNG]]


##### Working on a Task
**INFORMATION: Currently only Nuke is fully supported!**

When you have launched your tool, in this case Nuke, you always want to check if there are existing versions of the task. Go to "File" > "Open Published Script...", and you'll get presented with the "Open Published Script" dialog.
Here you select the task, and the latest version.

[[images/open_published_script.PNG]]

There may be a work file that wasn't been published yet, and when the system finds this you will be prompted to open this file.

[[images/newer_work_scene.PNG]]

If there aren't any previously published versions, you will need to publish an initial first version. Please see "Publishing" for guidelines on this.

#### Versioning
You are not obligated to version up the files. When a task comes back from a supervisor review its status will be "Pending Changes", and the work file will already be versioned up.

If you choose to version up the work file, please use "File" > "Save New Comp Version".


#### Publishing
When you want to publish your work, either to send off to the render farm, send to your supervisor or saving a first version, you need to use the publishing tool "Pyblish". You can read more about Pyblish at; [www.pyblish.com](http://pyblish.com/)

You can find this in "File" > "Publish". You will initially get presented with the Pyblish UI.

[[images/pyblish.PNG]]

When you hit the publish button, the work file will go through a validation process to check that all settings are correct. If the box is green the check was passed, but if the box is red the check has failed.

When a check has failed you may get a spanner symbol called "Repair" button, which you can click to fix the problem. Not all checks can be fixed like that though. To check what went wrong in a check, you can click the arrow next to the name of check, where you will be presented with the "Perspective" window.

[[images/pyblish_perspective.PNG]]

In Perspective you can find an error message, explaining what the problem is and how to fix it. You may have to click the arrow next to the message to expand for longer messages.

If you have any problems publishing please post in; https://baitstudio.slack.com/messages/support/

When you have fixed a check, either by clicking the Repair button or manually fixing it, you can reset and try publishing again.

When all checks are green and you are sending your work file off to render on the farm, the task in Ftrack will disappear from your Task Board.
