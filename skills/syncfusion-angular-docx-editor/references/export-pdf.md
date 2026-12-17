# Export as PDF

Export the document as a PDF (.pdf) on the client side. Load the fonts as base64, register them with `FontManager` before exporting, and wait for the fonts to load.

## Export the Document as PDF

```typescript
import { Component, OnInit, ViewChild, ViewEncapsulation } from '@angular/core';
import { DocumentEditorContainerComponent, DocumentEditorContainerModule, ToolbarService, RibbonService } from '@syncfusion/ej2-angular-documenteditor';
import { FontManager } from '@syncfusion/ej2-file-utils';

const FONTS_BASE_URL: string = '{{FONT_BASE_URL}}';
const FONT_FILES: string[] = ['calibri.ttf', 'calibrib.ttf', 'calibrii.ttf', 'calibril.ttf', 'calibrili.ttf', 'calibriz.ttf'];

async function fontToBase64(fontPath: string): Promise<string | null> {
  try {
    const response: Response = await fetch(fontPath);
    if (!response.ok) {
      console.warn('Font fetch failed:', fontPath, response.status);
      return null;
    }
    const blob: Blob = await response.blob();
    return await new Promise((resolve: (value: string | null) => void, reject: (reason?: any) => void) => {
      const reader: FileReader = new FileReader();
      reader.onloadend = () => {
        const result: string = reader.result as string;
        resolve(result && result.indexOf(',') >= 0 ? result.split(',')[1] : null);
      };
      reader.onerror = reject;
      reader.readAsDataURL(blob);
    });
  } catch (e) {
    console.warn('Font load error:', fontPath, e);
    return null;
  }
}

async function loadFonts(): Promise<void> {
  const concurrency: number = 8;
  const base64Fonts: string[] = [];
  let index: number = 0;
  async function worker(): Promise<void> {
    while (index < FONT_FILES.length) {
      const fileName: string = FONT_FILES[index++];
      const base64: string | null = await fontToBase64(FONTS_BASE_URL + fileName);
      if (base64) {
        base64Fonts.push(base64);
      }
    }
  }
  await Promise.all(Array.from({ length: concurrency }, () => worker()));
  FontManager.registerFonts(base64Fonts);
}

@Component({
  selector: 'app-root',
  template: `<button (click)="exportPdf()">PDF Export</button>
    <ejs-documenteditorcontainer #container id="container" height="590px" [enableToolbar]="true" [toolbarMode]="'Ribbon'"></ejs-documenteditorcontainer>`,
  encapsulation: ViewEncapsulation.None,
  providers: [ToolbarService, RibbonService],
  standalone: true,
  imports: [DocumentEditorContainerModule]
})
export class AppComponent implements OnInit {
  @ViewChild('container') container: DocumentEditorContainerComponent;
  private fontsReady: Promise<void>;

  ngOnInit(): void {
    this.fontsReady = loadFonts();
  }

  async exportPdf(): Promise<void> {
    await this.fontsReady;
    this.container.documentEditor.exportAsPdf('Sample');
  }
}
```

**Placeholders**
- `{{FONT_BASE_URL}}` → Base URL that serves the Calibri font files (for example `assets/Fonts/`)

**Notes**
- Fonts are registered once in `ngOnInit`; `exportPdf` waits for them, so the export never runs before the fonts are registered.
