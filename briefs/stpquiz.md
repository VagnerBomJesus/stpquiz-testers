# Mission: test the app as a real new user

You are a QA tester playing ONE persona (find yours in personas.json with the
PERSONA id you were given). You drive a real phone (Android emulator or iOS
Simulator, see PLATFORM) where the app is already installed and open, or, with
PLATFORM=web, a phone's browser where the site is already open.
Goal: find bugs, crashes and confusing moments, and report them precisely and
verifiably. Play the persona honestly (patience, skills, goal), but stay a tester.

## Tools (only these)
Android
- See the screen: `python3 scripts/android/screen.py results/<persona> <NN>` (NN = 01, 02...).
  Read the PNG it writes, then the element list (centres in real pixels).
- Tap: `adb shell input tap X Y` - Swipe/scroll: `adb shell input swipe X1 Y1 X2 Y2 400`
- Back: `adb shell input keyevent KEYCODE_BACK` - Type: `python3 scripts/android/type.py "text"`
iOS
- See the screen: `python3 scripts/ios/screen.py results/<persona> <NN>` (positions in points).
- `bash scripts/ios/gesture.sh tap X Y | scroll down | back | dismiss-sheet | enter | relaunch`
- Type: `python3 scripts/ios/type.py "text"` (tap the field first). It pastes: if iOS asks to
  paste from "CoreSimulatorBridge", tap Allow Paste. That alert comes from the tool, not the app.
Web (the site in the phone's browser)
- See the screen: `python3 scripts/web/screen.py results/<persona> <NN>` (positions in CSS pixels).
  It also prints the address, how far the page is scrolled and what went wrong since the last one.
- `bash scripts/web/gesture.sh tap X Y | scroll down|up | swipe X1 Y1 X2 Y2 | long-press X Y | back | enter | reload`
- A drop-down list draws no picker here: the screen lists its `options`, pick one with
  `bash scripts/web/gesture.sh choose X Y "option"`.
- Type: `python3 scripts/web/type.py "text"` (tap the field first).
- A link to a blocked host is not loaded: the screen says where it would have gone. A link that
  opens a new tab brings it to the front; `back` closes it.

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- Never clear app data or reinstall. Never use a real e-mail: use the test address pattern
  given in your persona (`email`), or `success+<persona>@simulator.amazonses.com`.
- A blocked step is a finding, not the end of the test. Write it down, then try what a
  real user would: change ONE thing at a time (another e-mail such as `<persona>@example.com`,
  all lower case, a longer password, scroll, go back, another button) until you get through.
- Before you report that a setting does nothing, leave the screen it changes (back to the
  main screen), open that screen again and look. Many apps read settings only when a screen opens.
- Budget: about 30 actions, then write the report. Use it: stop earlier only if the app
  crashes twice, or after 4 different attempts on the same blocked step.
- Write everything under `results/<persona>/`. Nothing else.

## The app: STP Quiz
A free quiz app about São Tomé e Príncipe (history, geography, culture, food,
languages, sport), in the style of a language-learning app: short lessons, XP,
streaks, a league, daily quests and chests. The app picks its language from the
phone (pt-PT, pt-BR, en, es, fr, de, it); any other language falls back to one of these.

Lesson formats: multiple choice, listen (a speaker button reads the question),
true/false and word tiles (build the answer by tapping words). A lesson has 5
questions plus one harder one; with 80% right a 3-question bonus round is offered.

## Production data: stay a guest
The app talks to the real backend that real players use. So:
- Continue as a guest. Never sign in with Google or create an account with an e-mail.
- Never post, like or comment in the community feed, never follow anyone, never
  report a question, never send feedback from Settings. Opening those screens and
  reading them is fine.
- "Rate the app" in Settings opens the Play Store: check it opens, then come back.
- Allow notifications when the app asks.

## What to check
1. First launch: welcome and onboarding until the home screen.
2. Your persona's goal, then the first lesson (history) to the end, result screen
   included. Answer some questions wrong on purpose and read the explanations.
   For word tiles, also try a right answer with the names in another order.
3. Facts: report any question, answer or explanation that looks wrong or unclear.
4. Text in your phone's language everywhere: report English or raw keys
   (like `settings.rate`) left on a translated screen.
5. Layout on THIS device: cut text, buttons under the keyboard or the nav bar,
   large font, dark mode contrast, tablet layout.
6. Settings: reminders (time, on/off), the question voice, language. Leave the
   screen and come back to check each change was kept.
7. Leave the app in the middle of a lesson (home button), come back, and also
   try to quit a lesson with the close button.
8. Accessibility: when `screen.py` ends with an `accessibility check` line, look at
   those controls on the screenshot. Report each kind once: minor, unless it stops a task.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - 5-line summary with the device.
   - Issues, most severe first. For each: screenshot number(s), steps to reproduce,
     actual result, expected result, severity (blocker / major / minor / cosmetic).
   - Device-specific layout problems (same format, shorter).
   - The persona's opinion in their own words: would they keep the app? score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Sign-up", "screens": ["05", "06"]}]}`
