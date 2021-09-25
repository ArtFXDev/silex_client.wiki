### Structure

You can create your commands in silex_client/commands folder, or in a subfolder of it. Be careful if you change a command of place, you need to change the path in every actions that use the command you moved.

```
📦silex_client
 ┗ 📂commands
   ┣ 📂command_category
   ┃ ┗ 📜your_command.py
   ┗ 📜your_command.py
```

### Implementation

A command is a class that must inherit from CommandBase.
```from silex_client.action.command_base import CommandBase```