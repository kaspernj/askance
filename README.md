# askance

Promise-based confirmation dialogs for React Native and Expo apps.

## Custom layouts

`ConfirmDialogHost` accepts `styles` for the card, message, actions and buttons.
Use `inlineActions` for content-width buttons that wrap instead of stretching
or stacking on narrow screens. `confirmFirst` puts confirm first in both the
visual and keyboard order. Both options default to `false`.

Pass a `HeaderComponent` to replace the accent and title. It receives the
resolved `title`, `titleTestID` and an `onClose` callback that cancels the
current request. Render the title with `testID={titleTestID}` and give the
close button a localized accessibility label.

## Usage

Mount the host once near the app root:

```jsx
import {ConfirmDialogHost} from "askance"

export default function App() {
  return <ConfirmDialogHost />
}
```

Ask for confirmation from handlers:

```js
import {confirmDialog} from "askance"

if (await confirmDialog("Are you sure?")) {
  await model.destroy()
}
```

Customize one dialog:

```js
await confirmDialog({
  cancelLabel: "Cancel",
  confirmLabel: "Delete",
  danger: true,
  message: "Delete this record?",
  title: "Confirm deletion"
})
```

## Keyboard

- `Enter` confirms.
- `Escape` cancels.
- Pressing the backdrop cancels.

## Test IDs

The default dialog root is `askance-confirm`.

- `askance-confirm-confirm`
- `askance-confirm-cancel`
- `askance-confirm-message`
- `askance-confirm-title`
