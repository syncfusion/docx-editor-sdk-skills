# Text Format

Format text and control text behavior in the Document Editor.

## Auto Capitalize First Letter of Sentences

Set `autoCorrectOptions.capitalizeFirstLetterOfSentences` to `true` to convert the first letter of a new sentence to uppercase while typing.

```js
var container = new ej.documenteditor.DocumentEditorContainer({
    documentEditorSettings: {
        autoCorrectOptions: {
            capitalizeFirstLetterOfSentences: true
        }
    }
});
container.appendTo('#container');
```

**Note:** Capitalization does not apply inside table cells.
