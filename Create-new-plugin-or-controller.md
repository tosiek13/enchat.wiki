To create new plugin or controller you need to follow this steps (or at least that's not marked as (*) - it means that step is optional):  
  
1. Create new class called xPlugin/xController which inherits from Plugin/CommandLineController in plugin.plugins/controller.controllers package where x is name of your plugin/controller (you don't have to stick to this but it's good practice). Implement it required method to do what you want.  
2. Depending on whether your plugin/controller is some message exchanged with server or just internal you need to add them Id into MessageId (in case it's message exchanged with server) or Id (in case it's internal plugin/controller).  
3. Go to CommandContainerBuilder and in method build() add code that register your plugin/controller or command. Use registerCommand, registerPlugin or registerController methods from CommandContainer class. As id write this you create in last step.
4. /(*) Go to HelpCommandsBuilder and in method build() add information about your new plugin/controller into it.

That's it!