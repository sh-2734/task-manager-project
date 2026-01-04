To-Do List
This is a command line based task manager

Using this CLI based task manager, a single user is able to set tasks with a title an description and sets the due date. The system uses the due date to set a priority for the task, where the earlier the due date is, the higher the priority. The system also stores the date the task is created. The system organises the tasks based on the priority, with the highest priority being placed first. The user is able to retrieve tasks in order to either view the description, or update any aspect of it. The user can also delete the tasks. When a user has completed the task, the 'completed' filter is added to it. If the task is overdue, the 'overdue' filter is added to it. This program uses object-oriented design and persistent storage.

Why structured this way
    -UUID used to generate IDs for tasks

How to run

Dependencies
    - (ask chatgpt if these bits are necessary)
    -core python stack


DELETE THIS BIT LATER
For interviews:
    I separated concerns by isolating the data model, business logic, persistence, and CLI.

What to write down (this is the key)

You should be able to write (in README or notes):

“Tasks are stored as X”

“Each task includes these fields”

“On startup, tasks are loaded and converted into objects”

“After any modification, tasks are saved”


