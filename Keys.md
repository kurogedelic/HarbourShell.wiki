# Keys

The Cardputer Zero has 46 keys. Fn, Sym and Shift latch in the keyboard hardware.
So Harbour's own gestures use Tab, Esc and Alt.

Rule of thumb: Harbour takes chords, holds and the Tab double tap.
A single Tab and a short Esc belong to the screen in front.

## System keys

| Key | Where | Does |
|---|---|---|
| Esc (short) | everywhere | Closes the innermost thing: input candidates, then the composition, a popup, a dialog (Cancel), a menu, the Agent panel, a field, a page (back). It never leaves an app from its top level. |
| Esc (hold 0.9 s) | in an app, the Agent panel | Leaves to Home. A gauge shows while you hold. Menus and the Agent panel close too. Unsaved work asks first. |
| Alt (tap alone) | everywhere | Opens the app menu. Alt again, Esc or Tab closes it. |
| Left / Right in the app menu | everywhere | Left opens the Harbour menu, Right goes back. |
| Ctrl+Tab, right click | everywhere | Also opens the app menu. Ctrl+Tab again closes it. |
| Tab (single) | the screen in front | The app's own Tab. On Home it switches grid and list. |
| Tab Tab (two taps within 300 ms) | screens where Tab has no use | Opens and closes the Agent panel. |
| Alt+Tab | everywhere | Opens and closes the Agent panel. |
| Tab (hold 1 s) | everywhere but the Terminal | Locks. A gauge shows while you hold. |
| Ctrl+Space | text screens | Japanese input on / off. |
| Ctrl+Shift+Space | text screens | Changes the kana mode. |
| F / X / Z / C | outside text entry | Up / Down / Left / Right without Fn. |
| Fn layer | everywhere | Arrows, F-keys, Home/End, Page keys, volume and brightness. Volume and brightness show a small notice. |

## Harbour menu

The anchor at the left of the menu bar is the Harbour menu.
Open it by clicking the anchor, or press Left from the open app menu.
It has: About, Settings, Home, Agent, Lock Screen, Restart, Power Off.

## Agent

The Agent is a chat panel. It works on the app behind it.
It needs a provider set up first: see [docs/AGENT.md](https://github.com/kurogedelic/HarbourShell/blob/main/docs/AGENT.md).
You can turn it off in Settings > Agent.

- Open: Tab Tab, Alt+Tab, or Harbour menu > Agent.
- Close: Tab Tab, Alt+Tab or Esc.
- In the Terminal, Text Editor, Browser, the Wi-Fi password page and apps with tabs, Tab is the screen's own key.
  There Tab Tab is just two Tabs. Use Alt+Tab.

## Tabs inside apps

In apps with tabs (Monitor, Infoscope, Interceptor, Devices, MIDI, Timer, Voice Memo, and Radio's two modes):

- Tab / Shift+Tab: next / previous tab.
- Left / Right do the same where the page has no other use for them.
- Number keys where the app has them (Monitor 1-6, Infoscope 1-4, Voice Memo 1-2).

## Tools with a tab strip

Interceptor, Devices, MIDI and Infoscope open on their tab strip:

- Left / Right (or a digit) choose a tab. The chosen tab is drawn solid.
- Return or Down goes into the page. The page has its own keys, shown at the foot of the screen. Tab moves to the next tab.
- Esc steps out one level at a time: page, tabs, tools.
- The app opens on the tool you used last.

## Letters for every control

Symbol keys need Sym on this keyboard, so every control has a letter key too. The symbol keys still work.

| Key | Does |
|---|---|
| F / X / Z / C | Up / Down / Left / Right |
| J / K | Make the chosen value smaller / bigger. Hold for bigger steps. |
| N / Shift+N | Next / previous item |

This covers Paint (brush size), Graph (zoom), Calendar (month), Timer, Tone, Tuner and MIDI Play.

## Find and save, key hints

- `/` on a list finds a row as you type. Up / Down go to the next match, Return keeps the row, Esc goes back.
- `S` saves the list as a CSV file in Documents.
- Key hints: a row of key caps slides up after a short pause. Change it in Settings > Display > Key hints.

## Lock screen

- Lock: hold Tab for 1 second, or Harbour menu > Lock Screen.
- Auto lock after idle time can be set in Settings > Lock Screen.
- Unlock: hold Tab again, press Up/Down 4 times, or scroll.

## Japanese input

See [Japanese input](Japanese-input) for the full key list.
While a word is being typed, the input method takes Esc and Tab (Tab commits).

## Sym layer

The Sym layer types ``! @ # $ % ^ & * ( ) ~ ` _ - + = [ ] { } ; : ' " < > \ | , . / ?``.

## Not tried on the device yet

These were checked with tests and scripted runs only:
Alt+Tab on the device keyboard, Shift+Tab with the latching Shift, and the 300 ms double tap by hand.
