# Todo App

A simple and efficient Todo application built with Python to help users manage daily tasks from the terminal.

## Features
- Add new tasks
- Edit existing tasks
- Delete tasks
- Mark tasks as completed
- Simple and easy-to-use interface

## Tech Stack
- Python 3.x
- VS Code (for development)

## Demo
If your app is terminal-based, you can add a screenshot of it running in VS Code or terminal:

<img width="620" height="623" alt="image" src="https://github.com/user-attachments/assets/bc2209a8-d7ae-4905-bef1-297f772dcaba" />




![Todo App Screenshot](screenshots/todo-terminal.png)

## Example Code

Here's how tasks are added in the app:

```python
def add_task(task_list, task):
    task_list.append({"task": task, "completed": False})
    print(f"Task '{task}' added successfully!")
