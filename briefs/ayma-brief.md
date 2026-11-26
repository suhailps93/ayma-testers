# Ayma Staging Test Brief

## App under test
- App: Ayma (Flutter), applicationId com.ayma.ayma_flutter
- Build: the staging branch of suhailps93/ayma-v2

## Sign in
- Sign in with the demo account: email test1@gmail.com, password Test123.
- If sign in fails, stop that flow and report exactly where it stopped, with a screenshot of the screen where it stopped.

## What to test
Work through each flow below like a first-time user. For every problem you find, file a bug report with numbered screenshots that show the problem step by step.

1. Text chat with Ayma: open a chat, send several messages, wait for replies, scroll back through the history, and check that messages render correctly and that nothing is clipped or missing.
2. Explore: open the Explore tab, open several profiles, and check the compatibility percentages shown on cards and inside profiles. Note any percentage that looks wrong, changes between views, or shows 0 percent without a clear reason.
3. Messages: open the Messages list, open a conversation from the list, and check that the list and the conversation agree with each other.
4. Notifications: open Notifications and check that entries load, make sense, and open the right place when tapped.
5. You tab and My Profile (the Storybook): open the You tab, open My Profile, and turn through the book pages. Open Contents and tap several chapter entries; check that each tap lands on the page where that chapter starts. Check that pages are not mostly blank, that text is not clipped at page edges, and that chapter titles do not sit alone at the bottom of a page.
6. Plan tab: open the Plan tab and exercise what is on it.
7. Settings: open Settings and walk through the settings screens (Appearance, Notifications, Privacy, Plan and Credits, and any others present). Check that every row opens the right screen and that toggles respond.

## Known limits - read before testing
- Voice calls cannot be tested on these emulators: there is no microphone and no audio path. Skip all voice features and do not file bugs about voice.
- Do not make purchases. Do not change account data beyond normal in-app use of the demo account.

## How to judge
- Judge like a first-time user seeing the app for the first time.
- File a bug for: freezes or hangs, taps that land on the wrong page, blank or mostly blank pages, clipped or overlapping text, wrong or inconsistent percentages, missing content, and anything that looks broken or confusing.
- Every bug report needs numbered screenshots and the exact steps you took before the problem appeared.
