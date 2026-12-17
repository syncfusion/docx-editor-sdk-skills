# Table Position

Retrieve the position of the table that contains the current selection.

> **Note:** The table position cannot be retrieved when the current selection is text within a table cell or when table cells are selected.

## Get Table Position

Retrieve the top and right position of the table that contains the current selection.

```cshtml
@Html.EJS().DocumentEditorContainer("container").Height("590px").EnableToolbar(true).Render()

<script>
    var container = document.getElementById("container").ej2_instances[0];

    var tablePosition = container.documentEditor.selection.getTablePosition();

    var tableTop = tablePosition.tableTopInCurrentPage;
    var tableRight = tablePosition.tableRightInCurrentPage;
</script>
```

- The `tableTopInCurrentPage` property returns the top position of the table relative to the current page.
- The `tableRightInCurrentPage` property returns the right position of the table relative to the current page.

**Placeholders**
- `container` → Replace with `{id of the DocumentEditorContainer}`

**Notes**
- For tables that span multiple pages, the returned values correspond to the portion of the table rendered on the current page.
- If the current selection is not inside a table, both properties return `0`.
