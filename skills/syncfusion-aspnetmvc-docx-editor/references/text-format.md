# Text Format

Format text and control text behavior in the Document Editor.

## Auto Capitalize First Letter of Sentences

Set `autoCorrectOptions.capitalizeFirstLetterOfSentences` to `true` to convert the first letter of a new sentence to uppercase while typing.

```cshtml
@Html.EJS().DocumentEditorContainer("container").EnableToolbar(true).DocumentEditorSettings("settings").Render()
<script>
    var settings = { autoCorrectOptions: { capitalizeFirstLetterOfSentences: true } };
</script>
```

**Note:** Capitalization does not apply inside table cells.
