# Haven issue #419 — OPPO/ColorOS touchpad two-finger scrolling

Issue: https://github.com/GlassHaven/Haven/issues/419

## Result

The issue has been reproduced, diagnosed, patched, and verified on the affected
physical hardware.

The existing #419 candidate fixes handle standard `ACTION_SCROLL` events, but
the OPPO Pad 3 Pro keyboard touchpad uses a different Android event form.
Handling the raw, officially classified two-finger swipe before Compose
reclassifies or drops it makes Terminal scrolling work.

## Test environment

- Tablet: OPPO Pad 3 Pro
- Input device: OPPO Pad 3 Pro Keyboard
- Input device ID observed during testing: `155`
- Android input source: `0x2002` (`SOURCE_MOUSE` / pointer-class source)
- Affected UI: Haven Terminal
- Working controls before the fix:
  - Touchscreen drag scrolling
  - Touchpad pointer movement and clicking
  - Touchpad click-and-drag
- Broken control before the fix:
  - Touchpad two-finger scrolling

## Raw event evidence

A standalone diagnostic APK recorded events at the Activity boundary.

ColorOS does **not** report this touchpad gesture as:

```text
ACTION_SCROLL + AXIS_VSCROLL
```

Instead, a two-finger swipe is reported as a buttonless mouse-source touch
stream:

```text
ACTION_DOWN -> ACTION_MOVE... -> ACTION_UP
source=0x2002
buttons=0x0
tool=1
classification=3
AXIS_VSCROLL=0
AXIS_HSCROLL=0
AXIS_SCROLL=0
```

On the Android SDK used by the project:

```text
MotionEvent.CLASSIFICATION_TWO_FINGER_SWIPE = 3
```

Example downward movement:

```text
DOWN y=1284.7 classification=3 buttons=0x0
MOVE y=1612.2 classification=3 buttons=0x0
MOVE y=2003.0 classification=3 buttons=0x0
MOVE y=2510.1 classification=3 buttons=0x0
UP   y=2510.1 classification=3 buttons=0x0
```

Example upward movement:

```text
DOWN y=1284.7 classification=3 buttons=0x0
MOVE y=1074.3 classification=3 buttons=0x0
MOVE y=560.2  classification=3 buttons=0x0
MOVE y=-249.2 classification=3 buttons=0x0
UP   y=-333.6 classification=3 buttons=0x0
```

A real touchpad click-and-drag is distinguishable:

```text
classification=0
buttons=0x1
ACTION_BUTTON_PRESS actionButton=1
```

This distinction allows the compatibility path to avoid changing normal mouse
drag behavior.

## Why the existing candidate fixes did not work

The following termlib commits were present in the tested source:

- `aa923d6` — advertises vertical scroll semantics
- `d5982c4` — handles touchpad `ACTION_SCROLL` through Compose's indirect
  pointer API

The `IndirectScrollNode` added by `d5982c4` only accepted:

```kotlin
native.actionMasked == MotionEvent.ACTION_SCROLL
```

On this ColorOS device:

1. No `ACTION_SCROLL` event is generated.
2. All scroll axes remain zero.
3. The classified `DOWN/MOVE/UP` stream reaches the Android Activity.
4. It does not reach termlib's ordinary `pointerInput` gesture loop.
5. On the tested Compose/ColorOS combination, it also does not produce a usable
   callback through the existing indirect `ACTION_SCROLL` handler.

Consequently, both candidate fixes remained inactive even though Compose lists
and Android system applications could scroll.

The termlib test application's `Scrolling` tab uses the same patched `Terminal`
component as its other tabs. Two-finger scrolling still failed there before the
additional fix, while touchscreen dragging continued to work.

## Implemented fix

The patch keeps the standard paths and adds support for the alternative Android
event representation.

### 1. Raw Compose/Android interop fallback

The Terminal content modifier uses `pointerInteropFilter` to inspect the native
`MotionEvent` before Compose excludes the ColorOS stream from its higher-level
pointer handlers.

It accepts only events where:

```kotlin
Build.VERSION.SDK_INT >= 29 &&
motionEvent.classification ==
    MotionEvent.CLASSIFICATION_TWO_FINGER_SWIPE
```

For the classified sequence:

- `ACTION_DOWN` records the initial Y coordinate.
- `ACTION_MOVE` calculates `deltaY` from consecutive native coordinates.
- `ACTION_UP` or `ACTION_CANCEL` clears the gesture state.
- The classified sequence is consumed after it has been claimed.

Because a normal mouse drag has `classification=0` and a pressed mouse button,
it does not enter this path.

### 2. Preserve Terminal behavior

The calculated movement reuses the existing Terminal behavior:

- Without a host gesture callback, local scrollback remains pixel-smooth.
- With a host callback, movement is accumulated using the existing
  `SCROLL_THRESHOLD_PX`.
- Completed steps are passed to `TerminalGestureCallback.onScroll`.
- If the host does not consume a step, local scrollback is updated.
- Existing scroll direction conventions are retained.

This preserves mouse-tracking behavior for applications such as tmux, vim, and
less, as well as Haven's local scrollback fallback.

### 3. Indirect-channel fallback

The indirect pointer node still handles standard:

```text
ACTION_SCROLL + AXIS_VSCROLL
```

It additionally understands
`CLASSIFICATION_TWO_FINGER_SWIPE` `DOWN/MOVE/UP` if another Android/Compose
combination exposes that representation through the indirect channel.

Therefore, the final handling paths are:

1. Standard Compose mouse-wheel scroll.
2. Standard Compose indirect touchpad `ACTION_SCROLL`.
3. Classified two-finger swipe on the indirect channel.
4. ColorOS classified two-finger swipe at the raw interop boundary.

## Files changed

- `lib/src/main/java/org/connectbot/terminal/Terminal.kt`
- `lib/src/main/java/org/connectbot/terminal/IndirectScroll.kt`

Patch file:

```text
Haven-issue-419-coloros.patch
```

## Verification

Build command:

```text
gradlew.bat --offline --no-daemon \
  -Dkotlin.compiler.execution.strategy=in-process \
  :test-app:assembleDebug
```

Build result:

```text
BUILD SUCCESSFUL
```

Hardware verification on the OPPO Pad 3 Pro:

- Two-finger touchpad scrolling works after the raw MotionEvent fallback.
- The diagnostic interception notification appeared, proving this path handled
  the gesture.
- Touchscreen single-finger scrolling still works.
- Touchpad click-and-drag still works.

The notification was test-only and has been removed from the clean patch and
final test APK.

## Artifacts

Clean termlib test APK:

```text
Haven-main/termlib/test-app/build/outputs/apk/debug/
terminal-test-coloros-final.apk
```

SHA-256:

```text
166F36F99943BA25DEBC14A9963F6CA7DD70F3E2B2B2011CA266D95907FB890A
```

Patch:

```text
Haven-issue-419-coloros.patch
```

## Suggested issue update

The OPPO Pad 3 Pro hardware test found that ColorOS does not emit
`ACTION_SCROLL` for this keyboard touchpad. It emits a buttonless
`SOURCE_MOUSE` `DOWN/MOVE/UP` stream with
`MotionEvent.CLASSIFICATION_TWO_FINGER_SWIPE` (`classification=3`), and all
scroll axes remain zero. The stream reaches `Activity.dispatchTouchEvent`, but
does not reach the existing termlib scroll handlers.

Adding a narrowly scoped `pointerInteropFilter` fallback for the official
two-finger-swipe classification, then routing its Y deltas through Terminal's
existing scroll logic, fixes the issue. This was verified on the affected OPPO
Pad 3 Pro hardware. Touchscreen scrolling and touchpad click-drag behavior
remain functional.

The attached patch contains the tested implementation.

---

## 中文摘要

OPPO Pad 3 Pro 键盘触摸板的双指滑动不会生成标准
`ACTION_SCROLL/AXIS_VSCROLL`，而是生成：

```text
SOURCE_MOUSE
DOWN/MOVE/UP
buttons=0
classification=3 (CLASSIFICATION_TWO_FINGER_SWIPE)
```

现有 #419 补丁只处理标准滚动事件，所以在该设备上不会触发。最终修复在
Compose 的 `pointerInteropFilter` 原生事件入口识别官方的双指滑动分类，
计算连续 Y 位移，并复用 Terminal 原有滚动逻辑。

该修复已在问题所涉及的 OPPO Pad 3 Pro 实机上验证：

- 触摸板双指滚动恢复正常；
- 触屏单指滚动正常；
- 触摸板按住拖动正常；
- 临时测试提示已经从最终补丁移除。
