A Step object represents an action or group of actions taken by a Character, and are primarily comprised of a command (the kind of action being taken), content (the action itself), and a target (usually the character undertaking the action). Some commands, like speaking or singing, are intended to have a visible effect, while others, like switching to a new sequence, are not. Your custom Stepwise client will need to parse each step and determine what action to take based upon its characteristics—what kind of action it is, who is doing it, etc.

### Public Properties

Property|Type|Description
:--|:--|:--
count|int|The number of times the sequence is allowed to repeat (-1 = infinite).
grouping|string|The grouping pattern for the sequence.
id|string|The unique id of the sequence.
isCompleted|bool|If true, the sequence has played all of its steps in the current repeat.
isExhausted|bool|If true, the sequence has played all of its repeats.
parentScore|Score|The Score that contains this sequence.
percentCompleted|float|The percentage of steps that have been played in the current repeat.
repeat|bool|If true, the sequence will repeat.
shuffle|bool|If true, the sequence will play its steps randomly.
stepIndex|int|Index of the current step.
steps|List<Step>|A list of the sequence's steps.
completions|int|The number of repeats the sequence has completed.

### Constructor

#### new Sequence(string text, Score score)

Creates a new Sequence from the given line-delimited string, owned by the given Score.

#### new Sequence(XMLElement xml, Score score)

Creates a new Sequence from the given Stepwise XML, owned by the given Score.