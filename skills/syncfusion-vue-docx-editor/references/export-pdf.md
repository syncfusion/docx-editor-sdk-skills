# Export as PDF

Export the document as a PDF (.pdf) on the client side. Load the fonts as base64, register them with `FontManager` before exporting, and wait for the fonts to load.

## Export the Document as PDF

```vue
<template>
  <div>
    <button @click="onClick">PDF Export</button>
    <ejs-documenteditorcontainer ref="container" height="590px" :enableToolbar="true" toolbarMode="Ribbon"></ejs-documenteditorcontainer>
  </div>
</template>

<script setup>
import { ref, provide } from 'vue';
import { DocumentEditorContainerComponent as EjsDocumenteditorcontainer, Toolbar, Ribbon } from '@syncfusion/ej2-vue-documenteditor';
import { FontManager } from '@syncfusion/ej2-file-utils';

const container = ref(null);
const FONTS_BASE_URL = '{{FONT_BASE_URL}}';
const FONT_FILES = ['calibri.ttf', 'calibrib.ttf', 'calibrii.ttf', 'calibril.ttf', 'calibrili.ttf', 'calibriz.ttf'];

async function fontToBase64(fontPath) {
  try {
    const response = await fetch(fontPath);
    if (!response.ok) {
      console.warn('Font fetch failed:', fontPath, response.status);
      return null;
    }
    const blob = await response.blob();
    return await new Promise((resolve, reject) => {
      const reader = new FileReader();
      reader.onloadend = () => {
        const result = reader.result;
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

async function loadFonts() {
  const concurrency = 8;
  const base64Fonts = [];
  let index = 0;
  async function worker() {
    while (index < FONT_FILES.length) {
      const fileName = FONT_FILES[index++];
      const base64 = await fontToBase64(FONTS_BASE_URL + fileName);
      if (base64) {
        base64Fonts.push(base64);
      }
    }
  }
  await Promise.all(Array.from({ length: concurrency }, () => worker()));
  FontManager.registerFonts(base64Fonts);
}

provide('DocumentEditorContainer', [Toolbar, Ribbon]);

const fontsReady = loadFonts();

const onClick = async () => {
  await fontsReady;
  container.value.ej2Instances.documentEditor.exportAsPdf('Sample');
};
</script>
```

**Placeholders**
- `{{FONT_BASE_URL}}` → Base URL that serves the Calibri font files (for example `/Fonts/`)

**Notes**
- Fonts are registered when the component is set up; `onClick` waits for them, so the export never runs before the fonts are registered.
