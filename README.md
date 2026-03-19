# Capstone Project – Task Manager

The Task Manager is a Python program designed to help a small business manage tasks assigned to each member of the team. The program allows users to register, add tasks, view all tasks, view their own tasks, and generate reports.

## Table of Contents
- [Installation](#installation)
- [Usage](#usage)
- [Credits](#credits)

## Installation
To use the Task Manager, follow these steps:

1. Clone the repository to your local machine.
2. Ensure you have Python installed on your system.
3. Open the `task_manager.py` file in your preferred code editor.
4. Run the `task_manager.py` file using the command `python task_manager.py`.

## Usage
Upon running the program, you will be prompted to enter a valid username and password. Once logged in, you will see the following menu:

```
Please select one of the following options:
r - register user
a - add task
va - view all tasks
vm - view my tasks
vc - view completed tasks
del - delete a task
ds - display statistics
gr - generate reports
e - exit
```

Here's a brief explanation of each option:

- `r`: Register a new user by providing a username and password.
- `a`: Add a new task by entering the username of the assigned person, the title, description, and due date of the task.
- `va`: View all tasks in an easy-to-read format.
- `vm`: View all tasks assigned to the current user, with the option to mark a task as complete or edit it.
- `vc`: View all completed tasks (only available for the admin user).
- `del`: Delete a specific task (only available for the admin user).
- `ds`: Display statistics about the tasks, such as the total number of tasks, completed tasks, and overdue tasks.
- `gr`: Generate two text files: `task_overview.txt` and `user_overview.txt`, which provide detailed information about the tasks and users, respectively.
- `e`: Exit the program.

## Credits
This project was developed by YevheniiaMykhailova as part of The University of Manchester Data Science course.
