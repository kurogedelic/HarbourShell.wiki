# Apps

## Built-in apps

- **Browser** (ブラウザ): a text-first web browser. Links, forms, dithered pictures, bookmarks, a reader view. No JavaScript.
- **Calculator** (電卓): a scientific calculator, algebraic or RPN. Tab opens its settings.
- **Calendar** (カレンダ): a month grid with today marked.
- **Camera** (カメラ): a dithered live preview from a USB webcam. Photos are saved as PNG in `~/Pictures`.
- **Clock** (時計): a world clock. A map with the night side, and the time in the selected city.
- **Files** (ファイル): browse files from your home folder. Copy, cut, paste, rename, delete to the Trash.
- **Images** (画像): view pictures in `~/Pictures` (png, jpg, bmp, gif), in colour or in 4 tones.
- **Infoscope**: channels in tabs. News reads RSS / Atom feeds. Search finds file names on the device and sends a web search to the Browser.
- **Interceptor**: a signal dashboard: Ethernet, Bluetooth, BLE, IR, USB and MIDI. BLE scan, IR decoding and MIDI input are not verified on the device yet.
- **Monitor** (モニタ): live system numbers on six pages: Summary, CPU, Memory, Power, Net, Disk.
- **Music** (音楽): plays music in `~/Music`. Track list and Now Playing.
- **Paint** (ペイント): a 1-bit paint program. 12 tools, patterns, zoom. Works with the keyboard alone or a mouse.
- **Radio** (ラジオ): internet radio and podcasts. Audio keeps playing when you leave the app. Use Radio > Stop Audio to stop it. Playback on the device still needs more testing.
- **Settings** (設定): device settings. See [Settings](Settings). It cannot be hidden.
- **Sheet** (表計算): a small spreadsheet, 8 columns x 99 rows, with formulas. Saves CSV.
- **Snake**: the snake game.
- **Terminal** (ターミナル): a terminal with a shell.
- **Text Editor** (テキスト): edit text files. It asks to save unsaved changes.
- **Timer** (タイマ): a stopwatch with laps, and a countdown timer.
- **Voice Memo** (ボイスメモ): records from the built-in microphone or a USB audio device. Files go to `~/Music/Recordings`.

## Apps from the official launcher

Harbour reads the same app list as the official launcher (`/usr/share/APPLaunch/applications/*.desktop`).
It shows them in the same order, with the same rules, next to the built-in apps.
New apps appear by themselves (Harbour checks every 3 seconds).

- An app gets a Harbour icon if its name matches a built-in package. Other apps get their own icon, turned into a 1-bit tile.
- If an installed app has the same name as a built-in app, the installed one replaces it.
- While an app starts, an "Opening" screen shows until the app draws on the screen.
- Hold Esc to leave an app. If it does not quit, Harbour stops it and returns.
- Apps with `Terminal=true` run in Harbour's terminal. This is not verified on the device yet.

## Home screen

- Home shows a 4x3 grid of icons, or a 2-column list. Tab switches.
- Number keys 1-9 jump to a page.
- Alt on Home opens the Home menu: New Folder, Move to Folder, Rename Folder, Delete Folder, Auto-organize.
- A **Recent** folder at the start shows the last 8 apps you opened.
- Hide or show apps in Settings > Apps.
