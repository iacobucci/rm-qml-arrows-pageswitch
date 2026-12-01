# qml-arrows-pageswitch

A lightweight `qmldiff` (`qt-resource-rebuilder`) mod for **xochitl** (tested on `3.28.0.172`) that adds **Previous Page** (`<`) and **Next Page** (`>`) buttons to the document toolbar, visible **only in landscape mode** where there is ample room between the editing tools and secondary tools.

## How It Works

The mod patches two QML files at runtime via `xovi` + `qt-resource-rebuilder`:

1. **`/qt/qml/xofm/libs/toolbar/qml/Toolbar.qml`**:
   - Adds `previousPageSelected` and `nextPageSelected` signals to `Toolbar`.
   - Inserts two `ArkControls.ToolButton` items (`qrc:/ark/icons/chevron_left` and `qrc:/ark/icons/chevron_right`) plus a balancing `Layout.fillWidth` / `Layout.fillHeight` spacer inside `GridLayout` (`toolLayout`), right after the first spacer `Item`.
   - Visibility is gated on `root.expanded && !(root.toolbarPositioner?.isPortraitOrientation ?? true)`, so portrait mode remains completely unchanged.
   - Buttons are automatically disabled at the boundaries (`root.currentPage > 0` and `root.currentPage < root.pageCount - 1`) to avoid accidentally creating a blank page when clicking Next on the last page.
   - Includes `PenInputBlocker` on each button to match the native toolbar buttons.

2. **`/qml/device/view/documentview/DocumentView.qml`**:
   - Connects `onPreviousPageSelected` to `root.moveBackward()`.
   - Connects `onNextPageSelected` to `root.moveForward()` (guarded by `root.currentPage < document.pageCount - 1`).

## Installation & Removal

Requires `xovi` and `qt-resource-rebuilder` installed on the reMarkable 2 (`root@remarkable` by default, override with `RM2_HOST`).

```bash
# Install and restart xochitl (with xovi)
./deploy.sh install

# Uninstall and restart xochitl
./deploy.sh remove
```
