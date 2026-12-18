# Import DOCX and HTML on the client side

Set `useClientSideImport` in `documentEditorSettings` to open supported files (DOCX and HTML) in the browser.

```cshtml
@Html.EJS().DocumentEditorContainer("container").Height("590px").Created("onCreated").Render()

<script>
  var container;
  function onCreated() {
    container = document.getElementById('container').ej2_instances[0];
    container.documentEditorSettings.useClientSideImport = true;
  }
</script>
```