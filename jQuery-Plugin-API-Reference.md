##Getting Started

Here's a simple example:

```javascript
// load the Stepwise document "story.xml" into the plugin and direct output to a div called "output"
$("div#output").stepwise({source:"story.xml"});

// store an instance of the plugin
var stepwise = $("div#output").data("plugin_stepwise");

// advance to the next step in the content whenever the mouse is clicked
$(document).mousedown(function() { stepwise.nextStep(); });
```

Now, whenever the mouse is clicked, `<div id="output">` will be updated with the content of the next step.

## Core
- Stepwise
- Score
- Step

## Effects
- AbstractEffect
- Stepfade
- Sheets