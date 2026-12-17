# Export as PDF

Export the document as a PDF (.pdf) on the client side. Load the fonts as base64, register them with `FontManager` before exporting, and wait for the fonts to load.

## Export the Document as PDF

```tsx
import { DocumentEditorContainerComponent, Toolbar, Ribbon } from '@syncfusion/ej2-react-documenteditor';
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

DocumentEditorContainerComponent.Inject(Toolbar, Ribbon);

const fontsReady: Promise<void> = loadFonts();

function PdfExport() {
  let container: DocumentEditorContainerComponent;

  const onClick = async () => {
    await fontsReady;
    container.documentEditor.exportAsPdf('Sample');
  };

  return (
    <div>
      <button id="export" onClick={onClick}>PDF Export</button>
      <DocumentEditorContainerComponent
        id="container"
        ref={(scope) => { container = scope; }}
        height={'590px'}
        enableToolbar={true}
        toolbarMode={'Ribbon'}
      />
    </div>
  );
}

export default PdfExport;
```

**Placeholders**
- `{{FONT_BASE_URL}}` → Base URL that serves the Calibri font files (for example `./public/Fonts/`)

**Notes**
- Fonts load when the module is imported; `onClick` waits for them, so the export never runs before the fonts are registered.
