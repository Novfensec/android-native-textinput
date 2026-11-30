# nativeinput

Android IME (Input Method Editor) bridge for Kivy's `TextInput`, plus a test app to verify it.

## Why this exists

On Android, Kivy's default `TextInput` goes through SDL2's keyboard handling. That path does not expose a full Android `InputConnection`, which causes issues with:

- Autocorrect and autocomplete suggestions
- Swipe / gesture typing (e.g., Gboard, SwiftKey)
- Composing text (in-progress words, CJK, Indic scripts)
- Batch surrounding-text deletion
- Keyboard layouts per `input_type` (`number`, `url`, `mail`, `tel`, `address`, `datetime`)

`nativeinput` replaces SDL2's soft-keyboard calls on Android with a small Java view (`KeyboardProxy`) that implements Android's `BaseInputConnection` and forwards events to Python via `pyjnius`.

On non-Android platforms (or if `pyjnius` is unavailable), `AndroidKeyboardProxy` becomes a no-op and `NativeTextInput` behaves like a standard Kivy `TextInput`.

---

## Project structure

- `src/nativeinput/app.py` — SDL2 keyboard patch, `_PyListener` (JNI callback bridge), `AndroidKeyboardProxy` mixin, `NativeTextInput` widget, and the `NativeTextInputTestApp` demo UI.
- `.java/org/novfensec/android/KeyboardProxy.java` — Invisible Android `View` (`ProxyView`) and `BaseInputConnection` implementation that manages focus, IME visibility, composing state, and window insets.
- `pyproject.toml` — Project metadata, dependencies (`pyjnius==1.7.0`, `kivy>=2.3.1` on Android, `ksproject` for Android builds), and `kivy-school` Android/iOS/macOS build settings.
- `AndroidManifest.tmpl.xml` / `build.tmpl.gradle.kts` — Android manifest and Gradle templates used during packaging.

---

## How it works

### 1. Disabling SDL2's soft keyboard calls

At startup on Android (`src/nativeinput/app.py`), `_patch_window_sdl()` replaces `WindowSDL.request_keyboard` and `WindowSDL.release_keyboard`. The patched versions call `WindowBase.request_keyboard` and `WindowBase.release_keyboard` so Kivy still creates and manages its internal keyboard/focus state, but SDL never opens or closes its own soft keyboard.

### 2. Invisible Android proxy view (`KeyboardProxy.java`)

When `KeyboardProxy(activity)` is constructed:

1. It creates an invisible `1x1` `ProxyView` (a subclass of `android.view.View` with `onCheckIsTextEditor()` returning `true`) and adds it to the Activity's content view.
2. When a `NativeTextInput` receives focus (`_bind_keyboard` -> `_start_proxy_keyboard`):
   - Python creates a `_PyListener` (`PythonJavaClass` implementing `KeyboardProxy$TextInputListener`) and registers it with `proxy.setListener(listener)`.
   - Python converts the widget's Kivy coordinates to Android screen coordinates (`android_y = window_height - (y + h)`) and calls `proxy.show(...)` with `input_type`, `keyboard_suggestions`, `multiline`, `Window.softinput_mode`, and the widget bounds.
   - Java updates `ProxyView` layout margins/size to match the widget, configures the window soft-input mode (`SOFT_INPUT_ADJUST_RESIZE` or `SOFT_INPUT_ADJUST_PAN`), requests focus on `ProxyView`, restarts input on `InputMethodManager`, and opens the IME (`WindowInsetsController.show(WindowInsets.Type.ime())` on Android 11+ / API 30+, or `InputMethodManager.showSoftInput` on older versions).
   - On Android 11+ (API 30+), when `softinput_mode` is `"resize"`, an `OnApplyWindowInsetsListener` pads the root content view using the system bars and IME bottom inset so the UI adjusts above the keyboard.
3. When focus is lost (`_unbind_keyboard` -> `_stop_proxy_keyboard`), Python calls `proxy.hide()`, which posts a 100 ms delayed runnable to hide the IME and notify `onHide()`.

### 3. Java -> Python input flow

`ProxyView.onCreateInputConnection` returns a `BaseInputConnection` that translates Android IME callbacks into `TextInputListener` calls. Every callback from Java runs on Android's UI thread, and `_PyListener` schedules the corresponding Python handler onto Kivy's main thread using `Clock.schedule_once(..., 0)`:

- **Composing text (`setComposingText`, `setComposingRegion`, `finishComposingText`)**:
  - Tracks `composingLength` in Java and calls `onComposing(composing, deleteBack)`.
  - Python deletes `delete_back` characters before the cursor (or deletes the active selection) and inserts the new `composing` string.
- **Committed text (`commitText`)**:
  - If any composing text is still open, Java first flushes it with `onComposing("", composingLength)`, then sends `onText(text)`.
  - Python deletes any active selection and inserts the text via `insert_text(text, False)`.
- **Batch deletion (`deleteSurroundingText`)**:
  - Calls `onDeleteSurrounding(beforeLength, afterLength)` so long-press delete or one-tap clear removes committed characters before/after the cursor or selection.
- **Key events (`sendKeyEvent`)**:
  - Physical keyboards, DPAD keys, Enter, Backspace, Delete, Escape, Home/End, and Page Up/Down are mapped to action names (`"backspace"`, `"del"`, `"enter"`, `"escape"`, `"left"`, `"right"`, `"up"`, `"down"`, `"home"`, `"end"`, `"pageup"`, `"pagedown"`) and sent via `onAction(action)`.
  - Python maps those to Kivy's `TextInput` actions (`backspace`, `del`, `enter`, `escape`, `cursor_left`, etc.) and calls `self._key_down(...)`.
  - If a key event produces a printable character (`event.getUnicodeChar() != 0`), such as on some numeric keypads, it falls back to `onText(...)`.
- **IME action button (`performEditorAction` - Done / Search / Go)**:
  - Sends `onAction("enter")` (which triggers `on_text_validate` on single-line inputs) and hides the IME if the field is single-line or the action is `IME_ACTION_DONE`.
- **Keyboard dismissed (`onHide`)**:
  - Clears `self.focus = False` on the widget if it is still focused.

### 4. Python -> Java state sync

Android keyboards need to know the current text and cursor/selection position to provide accurate suggestions, cursor-relative deletions, and gesture spacing (`getTextBeforeCursor`, `getTextAfterCursor`, `getSelectedText`, `getExtractedText`).

- `AndroidKeyboardProxy` binds to `cursor`, `selection_text`, and `text`.
- Whenever any of those change, `_proxy_update_selection` calls `proxy.updateState(sel_start, sel_end, self.text, notify_imm)`.
- When the change was triggered by the IME itself (`_proxy_ime_updating` is `True`), `notify_imm` is `False` so `InputMethodManager.updateSelection` is not called redundantly back into the IME.
- When the user taps inside the text or code updates the cursor/text directly, `notify_imm` is `True` and Java calls `InputMethodManager.updateSelection(...)`.

---

## Supported `input_type` and options

| Kivy `input_type` | Android `InputType` flags |
| --- | --- |
| `"text"` (default) | `TYPE_CLASS_TEXT \| TYPE_TEXT_FLAG_CAP_SENTENCES \| TYPE_TEXT_FLAG_AUTO_CORRECT` (+ `TYPE_TEXT_FLAG_MULTI_LINE` if `multiline=True`) |
| `"number"` | `TYPE_CLASS_NUMBER \| TYPE_NUMBER_FLAG_DECIMAL \| TYPE_NUMBER_FLAG_SIGNED` |
| `"url"` | `TYPE_CLASS_TEXT \| TYPE_TEXT_VARIATION_URI` |
| `"mail"` | `TYPE_CLASS_TEXT \| TYPE_TEXT_VARIATION_EMAIL_ADDRESS` |
| `"datetime"` | `TYPE_CLASS_DATETIME \| TYPE_DATETIME_VARIATION_NORMAL` |
| `"tel"` | `TYPE_CLASS_PHONE` |
| `"address"` | `TYPE_CLASS_TEXT \| TYPE_TEXT_VARIATION_POSTAL_ADDRESS` |
| `"null"` | `TYPE_NULL` |

Additional widget properties read when showing the keyboard:

- `keyboard_suggestions`: When `False` on text fields, adds `TYPE_TEXT_FLAG_NO_SUGGESTIONS` and `TYPE_TEXT_VARIATION_VISIBLE_PASSWORD`.
- `multiline`: Controls `TYPE_TEXT_FLAG_MULTI_LINE` and sets `IME_ACTION_NONE` instead of `IME_ACTION_DONE`.
- `Window.softinput_mode`: `"resize"` sets `SOFT_INPUT_ADJUST_RESIZE` (and enables inset padding on API 30+); anything else sets `SOFT_INPUT_ADJUST_PAN`.

---

## Usage

### Using `NativeTextInput`

Import and use `NativeTextInput` anywhere you would use Kivy's `TextInput`:

```python
from nativeinput.app import NativeTextInput

field = NativeTextInput(
    hint_text="Type here",
    input_type="text",
    keyboard_suggestions=True,
    multiline=False,
)
```

Make sure `_patch_window_sdl()` has run before widgets request the keyboard on Android (in `src/nativeinput/app.py`, it runs at module import time when `kivy.utils.platform == "android"`).

### Mixing into a custom `TextInput` subclass

Place `AndroidKeyboardProxy` before `TextInput` in the class inheritance order (MRO) so `_bind_keyboard` and `_unbind_keyboard` override `TextInput`:

```python
from kivy.uix.textinput import TextInput
from nativeinput.app import AndroidKeyboardProxy

class MyInput(AndroidKeyboardProxy, TextInput):
    pass
```

### Reusing in another Kivy Android project

1. Copy `.java/org/novfensec/android/KeyboardProxy.java` into your project's Java source directory so Gradle compiles it into the APK (`ksproject` automatically includes files under `.java/`).
2. Ensure `pyjnius` is included in your Android dependencies.
3. Copy `_patch_window_sdl()`, `_PyListener`, `AndroidKeyboardProxy`, and `NativeTextInput` from `src/nativeinput/app.py` (making sure `_patch_window_sdl()` runs before any `TextInput` requests the keyboard).

---

## Building and running

### Requirements

- Python `>= 3.13`
- `uv`
- Android SDK & NDK configured in `pyproject.toml` (defaults: `api = 36`, `min_api = 24`, `ndk = "28c"`, `arm64-v8a`)
- `ksproject` (listed in the `dev` dependency group)

### Build the Android APK

```bash
uv sync
uv run ksproject android build
```

`ksproject` automatically picks up `.java/org/novfensec/android/KeyboardProxy.java` during the Android build.

### Running on desktop

`pyproject.toml` marks `kivy>=2.3.1` as an Android-only dependency (`sys_platform == 'android'`). If you have Kivy installed in your Python environment on desktop, you can run the test app directly to verify the non-Android fallback:

```bash
uv run nativeinput
```

---

## Included test app

`NativeTextInputTestApp` in `src/nativeinput/app.py` renders a scrollable list of `NativeTextInput` fields alongside an on-screen event log (`text`, `on_text_validate`, and `focus` events):

- Text with autocorrect, autocomplete, and swipe/gesture typing
- Raw text with `keyboard_suggestions=False`
- `number`
- `url`
- `mail`
- `tel`
- `address`
- `multiline=True`
