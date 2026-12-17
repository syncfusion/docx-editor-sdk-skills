# Text Format

Format text and control text behavior in the Document Editor.

## Auto Capitalize First Letter of Sentences

Set `autoCorrectOptions.capitalizeFirstLetterOfSentences` to `true` to convert the first letter of a new sentence to uppercase while typing.

```ts
// specifies the template string for the DocumentEditorContainer component
template: `<ejs-documenteditorcontainer [documentEditorSettings]="settings" [enableToolbar]=true height="590px"></ejs-documenteditorcontainer>`

public settings: DocumentEditorSettingsModel = {
    autoCorrectOptions: {
        capitalizeFirstLetterOfSentences: true
    }
};
```

**Note:** Capitalization does not apply inside table cells.
