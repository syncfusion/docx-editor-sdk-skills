# Import DOCX and HTML on the client side

Set `useClientSideImport` in the Document Editor settings to open supported files (DOCX and HTML) in the browser.

```typescript
import { Component } from '@angular/core';
import { DocumentEditorContainerModule, ToolbarService } from '@syncfusion/ej2-angular-documenteditor';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [DocumentEditorContainerModule],
  providers: [ToolbarService],
  template: `<ejs-documenteditorcontainer
    height="590px"
    [enableToolbar]="true"
    [documentEditorSettings]="documentEditorSettings">
  </ejs-documenteditorcontainer>`
})
export class AppComponent {
  public documentEditorSettings = { useClientSideImport: true };
}
```