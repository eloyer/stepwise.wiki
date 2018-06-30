## Installation

First, install the Stepwise for Unity package, located in this repository at src/Unity/StepwiseForUnity_[version num].unitypackage.

To use Stepwise in your Unity project, at a minimum you'll need to add the [[Conductor|Conductor-(Unity-API)]] component to a game object in your scene. The [Conductor](Conductor-%28Unity-API%29) component includes a slot for a TextAsset—if you drop a plain text file or [Stepwise XML](Stepwise-XML-Reference) file into that slot, the [Conductor](Conductor-%28Unity-API%29) will load it automatically when the scene starts. The HelloWorld scene includes an example of this usage.

## HelloWorld Scene

This very simple implementation of Stepwise includes a Stepwise game object with a [Conductor](Conductor-%28Unity-API%29) component that is pre-filled with a simple Stepwise XML "Hello World" script. The script will be loaded automatically when the scene starts. You can also leave the Data File slot empty and load a script from code, in either plain text or [Stepwise XML](Stepwise-XML-Reference) formats, using the [Conductor](Conductor-%28Unity-API%29) object's Load methods.

That same game object also includes a StepLogger component which updates two fields in the scene's Canvas object to indicate the current status of the story and its output. Check the source of the StepLogger to see how to subscribe to important Stepwise events like OnScoreLoading, OnScorePrepared, and most important, OnStepExecuted.

## StepworksCatalog Scene

The StepworksCatalog scene interfaces with Stepworks ([http://step.works](http://step.works)), a website where users can create their own Stepwise stories, and where a catalog of existing stories is hosted.

The StepworksCatalog component loads the current library of stories hosted on Stepworks. Clicking on a story loads it into the scene's instance of Stepwise and starts it running.

Many of the Stepworks stories contain features which are too complex for this simple player to properly handle; multiple characters, images, video, and audio, musical notes, etc. Taken together, they make use of most of the full range of what's possible in Stepwise. When you're creating your own Stepwise clients, how you want to support those features is up to you. Exploring the "Browse" section of the Stepworks website will give you a sense of how some of these features might be supported. 

In addition, the StepworksCatalog scene includes a plain text input option, to demonstrate how users can create their own simple stories. At present, the plain text parser can only create simple linear looping stories, but this will likely be expanded in future.

Note that one way to create more complex stories is to visit the Stepworks website and use its [Google Sheets authoring](Creating-Stepwise-content-in-Google-Sheets) features. Every time a Google Sheets script is loaded into the Stepworks website, the [Stepwise XML](Stepwise-XML-Reference) script that results is output to the console of the web browser. The script can be copied from there and pasted into a text file in your Unity project.

## Building your own Stepwise client

Any Stepwise client needs to be able to do three things: load a story, trigger steps, and respond to steps once they are triggered. Optionally, you may also want to provide users with ways to create their own stories.

### Loading a story

The Conductor component is the base Stepwise component, the one that handles loading stories. You can load a story into this component either by dragging a TextAsset (in either Stepwise XML or plain text formats) into it's DataFile slot in the inspector, or by issuing a Load command on a Conductor instance with either a TextAsset or string in Stepwise XML or plain text formats. Plain text will be parsed into line-delimited steps.

When loading begins, the Conductor component will fire an OnScoreLoading event. If loading is successful, the component will fire an OnScorePrepared event. See the documentation for Conductor for examples of how to subscribe to these events.

### Triggering steps

To trigger the next step in the story, call NextStep() on the Conductor component. You can obviously do this in response to any kind of input—clicking a button, pressing a key, making a gesture. Every time NextStep() is called, the Conductor updates the current state of the story. This will have no visible effect, however, unless you are also...

### Handling executed steps

Because steps can contain other steps, trigger steps in other sequences, or even trigger entirely new sequences, calling NextStep() on the Conductor component may result in more than step being executed at once. To handle each step as it is executed, you will need to subscribe to the Step.OnStepExecuted event (see the documentation for Step for an example of how to subscribe to this event).

Once your step handler is up and running, you'll want to parse incoming steps as they are executed, taking action based on their commands, properties, and contents. For example, if you receive a "speak" command tied to a given character, you may want to display a speech balloon over that character's head, with the contents of the step shown inside. Of course, there are many other ways to respond to steps, but in general it is recommended that you build your Stepwise clients in as generalizable a way as possible—avoid the temptation to hard-code specific features to specific scripts, especially if you're planning to use Stepwise to allow users to load new stories from third-party sources, or create their own stories. Your project will be more versatile and valuable to users the more open it is to their content and the content of others.

### User-created stories

To get the most out of Stepwise, you may want to provide a way for users to create their own stories. This can easily be accomplished by providing a text field for the user to input line-delimited text, and then loading it directly into a Conductor component with the Load() method. Plain text stories must be linear, can not include appended or delayed steps, and can only contain one sequence, but even with these limitations your users may enjoy being able to write their own stories and see them brought to life in your project.

A workflow exists for more complex authoring using Google Sheets, but it is currently only available on the web at the [Stepworks website](http://step.works). Future development may involve porting the Google Sheets workflow to Unity, and/or building a title-independent custom authoring tool. If you'd like to help with either of these efforts, please [get in touch](http://step.works/index.php/contact).

### API Reference

For more details on using Stepwise in your Unity project, check the [[Stepwise Unity API Reference|Stepwise-Unity-API-Reference]].