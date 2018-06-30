Any Stepwise client needs to be able to do three things: load a story, trigger steps, and respond to steps once they are triggered. Optionally, you may also want to provide users with ways to create their own stories.

### Loading a story

The [Conductor](Conductor-%28Unity-API%29) component is the base Stepwise component, the one that handles loading stories. You can load a story into this component either by dragging a TextAsset (in either [Stepwise XML](Stepwise-XML-format] or plain text formats) into it's DataFile slot in the inspector, or by issuing a Load command on a [Conductor](Conductor-%28Unity-API%29) instance with either a TextAsset or string in [Stepwise XML](Stepwise-XML-format) or plain text formats. Plain text will be parsed into line-delimited steps.

When loading begins, the [Conductor](Conductor-%28Unity-API%29) component will fire an OnScoreLoading event. If loading is successful, the component will fire an OnScorePrepared event. See the documentation for [Conductor](Conductor-%28Unity-API%29) for examples of how to subscribe to these events.

### Triggering steps

To trigger the next step in the story, call NextStep() on the [Conductor](Conductor-%28Unity-API%29) component. You can obviously do this in response to any kind of input—clicking a button, pressing a key, making a gesture. Every time NextStep() is called, the Conductor updates the current state of the story. This will have no visible effect, however, unless you are also...

### Handling executed steps

Because steps can contain other steps, trigger steps in other sequences, or even trigger entirely new sequences, calling NextStep() on the [Conductor](Conductor-%28Unity-API%29) component may result in more than step being executed at once. To handle each step as it is executed, you will need to subscribe to the Step.OnStepExecuted event (see the documentation for [Step](Step-%28Unity-API%29) for an example of how to subscribe to this event).

Once your step handler is up and running, you'll want to parse incoming steps as they are executed, taking action based on their commands, properties, and contents. For example, if you receive a "speak" command tied to a given character, you may want to display a speech balloon over that character's head, with the contents of the step shown inside. Of course, there are many other ways to respond to steps, but in general it is recommended that you build your Stepwise clients in as generalizable a way as possible—avoid the temptation to hard-code specific features to specific scripts, especially if you're planning to use Stepwise to allow users to load new stories from third-party sources, or create their own stories. Your project will be more versatile and valuable to users the more open it is to their content and the content of others.

### User-created stories

To get the most out of Stepwise, you may want to provide a way for users to create their own stories. This can easily be accomplished by providing a text field for the user to input line-delimited text, and then loading it directly into a [Conductor](Conductor-%28Unity-API%29) component with the Load() method. Plain text stories must be linear, can not include appended or delayed steps, and can only contain one sequence, but even with these limitations your users may enjoy being able to write their own stories and see them brought to life in your project.

A workflow exists for more complex authoring using [Google Sheets](Creating-Stepwise-content-in-Google-Sheets), but it is currently only available on the web at the [Stepworks website](http://step.works). Future development may involve porting the Google Sheets workflow to Unity, and/or building a title-independent custom authoring tool. If you'd like to help with either of these efforts, please [get in touch](http://step.works/index.php/contact).

### API Reference

For more details on using Stepwise in your Unity project, check the [[Stepwise Unity API Reference|Stepwise-Unity-API-Reference]].