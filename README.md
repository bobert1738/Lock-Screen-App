# Lock Screen App

A passcode lock screen, built as a single web page: black background,
a red-orange border and a glass keypad.

1. Tap in any four digits. They show as numbers in the frosted box, then vanish.
2. Nothing happens for 12 seconds. The phone's flash starts flickering erratically 2 seconds before the end of that wait.
3. Red light blooms out of the middle and builds into a wild red and white glow (spinning rays, pulsing white core) behind the glass keypad, then fades slowly back. The flash stops when the glow ends.
4. One second later the code types itself back in over 3 seconds.
5. "Phone Unlocked" appears, and right after the last digit the border disappears and the screen opens to the Home Screen.

Double-tap the Home Screen to lock again. Cancel clears a partly entered code.

The flash needs camera permission and a browser that lets a web page switch the
torch (Safari on iOS 17.4 or later, Chrome on Android). Tap Emergency to check it: it asks
for the camera, blinks the flash twice and says why if it can't. The flicker is fast and uneven; flashing light can affect people with photosensitive epilepsy.

## Files

- `index.html` – the app (timings are at the top of the script)
- `home.jpg` – Home Screen shown after unlocking

## Running it

Open `index.html` in a browser, or turn on GitHub Pages for this repo
(Settings → Pages → Deploy from branch → `main`, `/root`).
