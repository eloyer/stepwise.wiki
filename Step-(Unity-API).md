A Step object represents an action or group of actions taken by a [Character](Character-%28Unity-API%29), and are primarily comprised of a command (the kind of action being taken), content (the action itself), and a target (usually the character undertaking the action). Some commands, like speaking or singing, are intended to have a visible effect, while others, like switching to a new sequence, are not. Your custom Stepwise client will need to parse each step and determine what action to take based upon its characteristics—what kind of action it is, who is doing it, etc.

### Public Properties

Property|Type|Description
:--|:--|:--
append|bool|If true, the contents of this step should be appended to any existing displayed steps from the same [Character](Character-%28Unity-API%29). If false, the contents of the step should replace existing steps.
atDate|DateTime|The diagetic date at which the step should be executed (if any).
autoStart|bool|Whether the sequence targeted by the step (if any) should be played immediately.
command|string|The command the step will execute.
content|string|The content of the step.
data|XMLNode|The XML data used to create this step.
date|DateTime|The diagetic date specified by the step (if any).
delay|float|The number of pulses that will elapse before the step is played. When a step is executed, this delay will already have elapsed.
destination|object|The destination Stepwise object referenced by the step (usually a [Sequence](Sequence-%28Unity-API%29)).
isSubstep|bool|If true, this step is the child of a group.
itemRef|string|The id of the item the step references (if any).
parentScore|[Score](Score-%28Unity-API%29)|The [Score](Score-%28Unity-API%29) that contains this step.
substeps|List<Step>|If this step is a group, the steps it contains.
target|object|The Stepwise object targeted by the step (usually a [Character](Character-%28Unity-API%29)).
tone|[SpeechTone](SpeechTone-%28Unity-API%29)|The tone with which the step is uttered.
type|string|The step's type (used sparingly).
units|[TemperatureUnits](TemperatureUnits-%28Unity-API%29)|The units in which the step's temperature is expressed (if the step specifies any).
weather|[WeatherConditions](WeatherConditions-%28Unity-API%29)|The weather conditions specified by the step (if any).

### Constructor

#### new Step(string text, Score score)

Creates a new Step from the given string, owned by the given [Score](Score-%28Unity-API%29).

#### new Step(XMLElement xml, Score score)

Creates a new Step from the given [Stepwise XML](Stepwise-XML-Reference), owned by the given [Score](Score-%28Unity-API%29).

### Events

#### OnStepExecuted

This event is called when a Step is executed. You can subscribe to this event as follows:

```C#
void Start() {
	Step. OnStepExecuted += HandleStepExecuted
}

public virtual void HandleStepExecuted(Step step) {
	// a step has been executed
}
```