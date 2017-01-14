## Loading Content

There are a few different ways to get content into Stepwise.

### Stepwise XML file or document

Stepwise XML is the base format Stepwise understands--all of the other content input methods convert to it. You can load a Stepwise XML file directly by specifying the path to the file and the appropriate data type:

```javascript
$("#output").stepwise({source:"story.xml", dataType:"xmlfile"});
```

To load a Stepwise XML document directly, just pass it in as the source parameter, and use the "xml" data type:

```javascript
$("#output").stepwise({source:xmlDoc, dataType:"xml"});
```

### Plain text file or document

Content creators will rarely want to author in XML directly, so Stepwise includes a plain text parser which converts every line into a discrete step. To load a text file, specify the path to the file and use the "textfile" data type:

```javascript
$("#output").stepwise({source:"text-file.doc", datatype:"textfile"});
```

You can also load a string directly:

```javascript
var str = "Hello" + "\n" + "world";
$("#output").stepwise({source:str, datatype:"text"});
```

### Google Sheets document

A more robust option is the Google Sheets parser, which converts a specially formatted Sheets document into Stepwise XML. The Google Sheets document must first be published to the web in Google Sheets using File > Publish to the Web. This is the fastest way to author sophisticated Stepwise content. You can pass in either the document's URL (it's actual URL, not its Publish to the Web link) or its id.

```javascript
$.fn.stepwise.getXMLFromSheet(sheetURLOrId, function(xml) {
	$("#output").stepwise(source: xml, dataType: 'xml');
});
```

## Handling Output

By default, Stepwise will output the visible content (if any) of individual steps to the DOM element referenced in the selector (in the examples above, the element with the id "output").

## Core
- Stepwise
- Score
- Step

## Utilities
- Sheets

## Effects
- AbstractEffect
- Stepfade