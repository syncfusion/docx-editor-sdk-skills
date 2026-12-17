# Format Painter

Copy character and paragraph formatting from selected content and apply it to other content in the document. Available in the **Home** tab of the ribbon under the **Clipboard** group, with keyboard shortcuts and programmatic APIs.

## Use Format Painter Using the UI

- Select the content whose formatting needs to be copied.
- Click **Format Painter** from the **Home** tab in the ribbon.
- Select the target content where the formatting should be applied.
- Double-click **Format Painter** to keep it active and apply the copied formatting to multiple selections.
- Press **Esc** or click **Format Painter** again to exit Format Painter mode.

### Keyboard Shortcuts

| Action | Shortcut |
|----------|----------|
| Copy formatting | `Ctrl + Alt + C` |
| Apply copied formatting | `Ctrl + Alt + V` |

> **Note:** When Format Painter is activated in persistent mode, the copied formatting can be applied to multiple selections until it is cancelled.

## Copy Formatting

Copy the formatting of the current selection and activate Format Painter.

```tsx
container.current.documentEditor.selection.copyFormat();
```

## Copy Formatting in Persistent Mode

Keep Format Painter active so the copied formatting can be applied to multiple selections without invoking `copyFormat` again.

```tsx
container.current.documentEditor.selection.copyFormat(true);
```

## Apply Copied Formatting

Apply the copied formatting to the current selection.

```tsx
container.current.documentEditor.selection.applyCopiedFormat();
```

> **Note:** When Format Painter is not in persistent mode, it is automatically deactivated after the formatting is applied.

## Check Whether Format Painter Is Active

Determine whether Format Painter mode is currently active.

```tsx
let isActive: boolean = container.current.documentEditor.selection.isFormatPainterActive;
```

## Cancel Format Painter

Cancel Format Painter and clear the copied formatting.

```tsx
container.current.documentEditor.selection.cancelFormatPainter();
```

> **Note:** After Format Painter is cancelled, the copied formatting cannot be applied again until the `copyFormat` method is invoked.

## API Summary

| Member | Type | Description |
|--------|------|-------------|
| `copyFormat(isPersistent?: boolean)` | Method | Copies the formatting of the current selection and activates Format Painter. `isPersistent` is optional (default `false`); when `true`, Format Painter remains active for multiple selections. |
| `applyCopiedFormat()` | Method | Applies the copied formatting to the current selection. Deactivates Format Painter if not in persistent mode. |
| `cancelFormatPainter()` | Method | Cancels Format Painter and clears the copied formatting. |
| `isFormatPainterActive` | Property (boolean) | Returns `true` when Format Painter mode is currently active; otherwise, `false`. |

## Notes

- Enable the ribbon (`enableRibbon` on the DocumentEditorContainer) to expose the **Format Painter** button in the **Home** tab under the **Clipboard** group.
- In non-persistent mode, Format Painter is automatically deactivated after one `applyCopiedFormat` call.
- The copied formatting stays available until Format Painter is cancelled or the document is changed.
