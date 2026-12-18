# Import DOCX and HTML on the client side

Set `useClientSideImport` in `documentEditorSettings` to open supported files (DOCX and HTML) in the browser.

```js
import { DocumentEditorContainer, Toolbar } from '@syncfusion/ej2-documenteditor';

DocumentEditorContainer.Inject(Toolbar);

const documentEditor = new DocumentEditorContainer({
  height: '590px',
  enableToolbar: true,
  documentEditorSettings: { useClientSideImport: true }
});

documentEditor.appendTo('#DocumentEditor');
```