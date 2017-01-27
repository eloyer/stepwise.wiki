## Easy output to a DOM element

By default, Stepwise will output the visible content of individual steps to the DOM element referenced in the selector (in the example below, the element with the id "output").

```javascript
$("#output").stepwise("1 2 3 and");
```

## More sophisticated output with Stepwise effects

For more robust output handling with minimal effort, you can use Stepwise effects. Effects bundle commonly used functionality into discrete modules, including the ability to direct output from individual characters to separate DOM elements.

- [Effect options and methods](Effect-options-and-methods)
- [Stepfade effect](Effect-options-and-methods#Stepfade)
- [GibberSynth effect](Effect-options-and-methods#GibberSynth)