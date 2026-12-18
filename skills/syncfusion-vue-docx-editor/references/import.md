# Import DOCX and HTML on the client side

Set `useClientSideImport` in `documentEditorSettings` to open supported files (DOCX and HTML) in the browser.

```vue
<template>
  <DocumentEditorContainerComponent
    id="container"
    height="590px"
    :enableToolbar="true"
    :documentEditorSettings="documentEditorSettings"
  />
</template>

<script setup lang="ts">
import { DocumentEditorContainerComponent, Toolbar } from '@syncfusion/ej2-vue-documenteditor';

DocumentEditorContainerComponent.Inject(Toolbar);

const documentEditorSettings = { useClientSideImport: true };
</script>
```