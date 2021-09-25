The actions defines what are the options to the user. An action could be thought as a shelf button in a DCC. When the user execute an action, the actual action is resolved according to the context and then all the commands that compose the resolved action are executed in order.

### Structure

You can create your actions in config/actions folder, or in a subfolder of it.

```
📦config
 ┗ 📂actions
   ┣ 📂action_category
   ┃ ┗ 📜your_action.yml
   ┗ 📜your_action.yml
```

### Definition schema

An action definition is a yaml file that defines the commands to execute and there parameters. An action can inherit from an other.