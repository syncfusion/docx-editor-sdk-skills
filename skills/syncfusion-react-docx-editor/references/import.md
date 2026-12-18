# Import DOCX and HTML on the client side

Set `useClientSideImport` in `documentEditorSettings` to open supported files (DOCX and HTML) in the browser.

```tsx
import { DocumentEditorContainerComponent, Toolbar } from '@syncfusion/ej2-react-documenteditor';

DocumentEditorContainerComponent.Inject(Toolbar);

function App() {
  const documentEditorSettings = { useClientSideImport: true };

  return (
    <DocumentEditorContainerComponent
      id="container"
      height="590px"
      enableToolbar={true}
      documentEditorSettings={documentEditorSettings}
    />
  );
}

export default App;
```