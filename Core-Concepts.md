The Silex client repository implements some concepts that are bound to the Silex pipeline. The other repositories like silex_maya, silex_houdini... Are like plug-ins that uses these concepts

### Context

The Context object is the entry point for most things you can do with silex_client. It uses REZ to keep track of the context, and REZ's ephemerals to get the current shot, asset, project...
For example to launch silex_client in the context of the sequence 20, of the shot 130 of the project MY_PROJECT, you would do:

```
rez env silex_client .project-==MY_PROJECT, .sequence-==20, .shot-==130
```

From this virtual environment you can launch silex_client any time you can and the context will be first checked, to make sure the entities exists on the database, and retrieved.

The context is used multiple times, in silex_client, every actions you execute will be dependent of the context you are in.

### Actions

Whenever a user wants to do something on the pipeline, it will be through an action. An action is a list of commands that can communicate together through a stream (by getting the returned value of the upstream command) and through the ActionQuery object (an object that keeps track of the action progression, commands can store in any data they want for the other commands).

When an action is created, it is resolved according to the context it is created from. The context is then baked in the action, if the user changes the context the action will still work like if it was in the context it was created from.
The idea is to have multiple definition of the same action, and silex_client will make sur to pick the right one according to the context. Since actions can inherit from each other, you can create base actions that will be reused in the different implementations of each actions.
As an example, for one action publish, silex_client would have to chose according to a graph like this:

[![action_graph](https://github.com/ArtFXDev/silex_client/blob/dev/docs/media/uml/action_inheritance.png?raw=true)](https://github.com/ArtFXDev/silex_client/blob/dev/docs/media/uml/action_inheritance.png?raw=true)

An action is represented by an ActionQuery object. This object is meant to keep track of the progression of the action and to communicate with the web UI to prompt the user for some parameters, keep him informed of the progression and the potential errors. Everything that is related to the action is stored in this ActionQuery object, this object will be responsible to transfer all the infos about the action and all the updates.
The ActionQuery object will make comings and goings between the execution of the action in the DCC and the UI. The parcours of an ActionQuery object could be represented like this: 

[![action_pingpong](https://raw.githubusercontent.com/ArtFXDev/silex_client/dev/docs/media/uml/action_ping_ping.png?raw=true)](https://raw.githubusercontent.com/ArtFXDev/silex_client/dev/docs/media/uml/action_ping_ping.png?raw=true)

### Commands

Commands compose the actions. A command definition is a piece of standalone code that can be called from an action. You can think of them like a function.

### Event loop

Everything silex_client executes is executed in a secondary thread to avoid freezing the DCCs while executing. This thread is running an asyncio event loop that runs the tasks responsible to:

- Communicate with the UI through websocket
- Execute the commands of the actions.

The EventLoop class is here to allow you to send tasks to the event loop. Some methods are present twice, one prefixed with async_ and one without. It means that the version with async_ is meant to be called from within the loop (from other tasks) and the one without, from the main thread. The reason is that the version without the async_ prefix will make sure to send the task to the event loop in a thread safe manner.