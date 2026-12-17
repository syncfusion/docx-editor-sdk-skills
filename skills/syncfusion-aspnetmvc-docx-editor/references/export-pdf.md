# Export as PDF

Export the document as a PDF (.pdf) on the client side. Load the fonts as base64, register them with `FontManager` before exporting, and wait for the fonts to load.

## Export the Document as PDF

```cshtml
@Html.EJS().Button("element").Content("PDF Export").Click("exportPdf").Render()
@Html.EJS().DocumentEditorContainer("container").ToolbarMode(Syncfusion.EJ2.DocumentEditor.ToolbarMode.Ribbon).Created("onCreated").Height("590px").Render()

<script>
  ej.documenteditor.DocumentEditorContainer.Inject(ej.documenteditor.Toolbar, ej.documenteditor.Ribbon);

  var FONTS_BASE_URL = '{{FONT_BASE_URL}}';
  var FONT_FILES = ['calibri.ttf', 'calibrib.ttf', 'calibrii.ttf', 'calibril.ttf', 'calibrili.ttf', 'calibriz.ttf'];

  function fontToBase64(fontPath) {
    return fetch(fontPath).then(function (response) {
      if (!response.ok) {
        console.warn('Font fetch failed:', fontPath, response.status);
        return null;
      }
      return response.blob().then(function (blob) {
        return new Promise(function (resolve, reject) {
          var reader = new FileReader();
          reader.onloadend = function () {
            var result = reader.result;
            resolve(result && result.indexOf(',') >= 0 ? result.split(',')[1] : null);
          };
          reader.onerror = reject;
          reader.readAsDataURL(blob);
        });
      });
    }).catch(function (e) {
      console.warn('Font load error:', fontPath, e);
      return null;
    });
  }

  function loadFonts() {
    var concurrency = 8;
    var base64Fonts = [];
    var index = 0;
    function worker() {
      if (index >= FONT_FILES.length) {
        return Promise.resolve();
      }
      var fileName = FONT_FILES[index++];
      return fontToBase64(FONTS_BASE_URL + fileName).then(function (base64) {
        if (base64) {
          base64Fonts.push(base64);
        }
        return worker();
      });
    }
    var workers = [];
    for (var i = 0; i < concurrency; i++) {
      workers.push(worker());
    }
    return Promise.all(workers).then(function () {
      ej.fileutils.FontManager.registerFonts(base64Fonts);
    });
  }

  var container;
  var fontsReady;
  function onCreated() {
    container = document.getElementById('container').ej2_instances[0];
    fontsReady = loadFonts();
  }

  function exportPdf() {
    fontsReady.then(function () {
      container.documentEditor.exportAsPdf('Sample');
    });
  }
</script>
```

**Placeholders**
- `{{FONT_BASE_URL}}` → Base URL that serves the Calibri font files (for example `/Fonts/`)

**Notes**
- Fonts are registered when the editor is created; `exportPdf` waits for them, so the export never runs before the fonts are registered.
