# EmuMapper guide

**Contents**

- [Before you start](#before-you-start)
- [First launch](#first-launch)
- [Everyday use](#everyday-use)
- [Emulators](#emulators)
- [Settings](#settings)
- [Something doesn't work](#something-doesnt-work)

---

## Before you start

- **Open each emulator once**, then close it. EmuMapper edits the settings file the emulator creates on its first launch.
- EmuMapper is used **with a controller**, not with the touchscreen: D-pad to move, **A** to confirm, **B** to go back.

---

## First launch

### 1. Welcome

<img src="images/first_welcome.png" width="600" alt="Welcome page"/>

A short presentation of the app. Press **A** to continue.

### 2. Choose your emulators

<img src="images/first_emulators.png" width="600" alt="Emulator choice"/>

Every supported emulator installed on the console is listed and already enabled. To turn one off, press **right** to reach the list, then **A** on the emulator. EmuMapper never writes to an emulator that is off.

### 3. Choose your games folders

<img src="images/first_games.png" width="600" alt="Games folder choice"/>

This page only appears if DuckStation or NetherSX2 is enabled. Select the folder that holds the games of each one: without it, your controllers won't work in their games. [Why it is needed](#duckstation-and-nethersx2).

You can also skip this page and choose the folders later in **Settings › Emulators**.

### 4. Confirm the built-in controller

EmuMapper needs to know which controller is the console itself. If it knows your console, it recognises it by itself:

<img src="images/first_confirm.png" width="600" alt="Built-in controller recognised"/>

Press **A** to confirm.

If it doesn't know your console, it asks you to press a button:

<img src="images/first_press.png" width="600" alt="Waiting for a button of the console"/>

Press any button **on the console itself**, then confirm. You can change it later in **Settings › General › Built-In Controllers**.

### 5. Ready

<img src="images/first_ready.png" width="600" alt="Last page with quick help"/>

A few tips, then **A** opens the main screen. You can connect your controllers.

---

## Everyday use

> [!IMPORTANT]
> Turn on your controllers **before** starting the game. Most emulators only read their controllers when a game starts. DuckStation and NetherSX2 are the exception: a controller they already know can be turned on at any time.

**Who is Player 1?**

- With no external controller, the console is Player 1.
- When external controllers are connected, they take the player slots, in the order they connected. The console is no longer a player.
- When the last one disconnects, the console is Player 1 again.
- Up to 4 players.

**Writing modes**

| Mode | What it does |
|---|---|
| **Automatic** (default) | Writes each time a controller connects, disconnects or changes player, even when EmuMapper is in the background. A notification shows it is active. |
| **Manual** | Writes only when you hold **Start** for one second on the main screen. Nothing runs in the background. |

---

## Emulators

| Emulator | System | Controller turned on during a game | Good to know |
|---|---|---|---|
| **Eden Nightly** | Switch | Works from the next game launch | Recommended over Eden stable |
| **Eden** (stable) | Switch | Needs a restart of Eden | [Controllers are sometimes only recognised after a full restart of Eden](#eden-stable-and-citron) |
| **Citron** | Switch | Probably like Eden stable, not tested yet | [Same advice as Eden stable](#eden-stable-and-citron) |
| **Lemon** | Switch | Works from the next game launch | |
| **Hokkaido** | Switch 2 | Works from the next game launch | The Nightly version is not supported yet |
| **Dolphin** | GameCube | Not supported: turn it on before the game | GameCube controllers only, not Wii |
| **DuckStation** | PS1 | Works right away if the controller has already been connected once with EmuMapper. A brand new one works from the next game launch | `.chd` games, [needs a games folder](#duckstation-and-nethersx2) |
| **NetherSX2** | PS2 | Works right away if the controller has already been connected once with EmuMapper. A brand new one works from the next game launch | `.iso` games, [needs a games folder](#duckstation-and-nethersx2) |

### Eden stable and Citron

Eden stable reads its controllers once, when the app starts. When you leave a game, it saves the old controllers again, over what EmuMapper wrote.

- Turn on your controllers **before opening Eden**.
- If they still don't work, fully close Eden: **Android settings › Apps › Eden › Force stop**. Then turn the controller off and on again, so EmuMapper writes again, and start your game.
- Better: use **Eden Nightly** or **Lemon**, which read their controllers again at each game launch.
- Using **ES-DE** also helps. The Android launcher can start Eden in the background before you open it, with the old controllers. Starting your games from ES-DE avoids this, as long as you don't go back to the Android launcher.

Citron has not been tested on this point, but it should behave the same way.

### DuckStation and NetherSX2

These two emulators don't let other apps change their main controller settings. EmuMapper creates a controller profile named `emumapper` and links each of your games to it. That is why it needs your games folder.

- Supported games: **`.chd`** for DuckStation, **`.iso`** for NetherSX2. Other formats are not supported yet.
- **Two players**: Player 1 on the first port, every other controller on the second.
- A game you already linked to another profile is left alone.
- Games you add to the folder later are linked by themselves, the next time a controller connects.

### Not supported

- **RetroArch**: not offered for now. It assigns controllers by itself.
- **ARMSX2**: it keeps its controllers in private storage that other apps can't reach. Its own **Auto** mode works well.

---

## Settings

Press **Select** on the main screen to open the settings.

### General

<img src="images/general.png" width="600" alt="General settings"/>

| Setting | What it does |
|---|---|
| **Theme** | Light or dark |
| **Language** | System, English or French |
| **Sounds** | Turns the interface sounds on or off |
| **Writing Mode** | [Automatic or manual](#everyday-use) |
| **Built-In Controllers** | Which controller is the console itself |

### Emulators

<img src="images/emulators.png" width="600" alt="Emulator settings"/>

Turns each emulator on or off. EmuMapper never writes to an emulator that is off. The games folders of DuckStation and NetherSX2 are here too.

### Visuals

<img src="images/visuals.png" width="600" alt="Visual settings"/>

Chooses the picture of each controller: brand, model and colour. You can also add your own picture. It only changes how EmuMapper looks: a controller without a picture works just as well.

### Mapping

<img src="images/mapping.png" width="600" alt="Mapping settings"/>

If a button does the wrong thing in your games, select the controller here, choose the button, then press the one to use instead. **Reset layout** brings the default buttons back.

### Advanced

<img src="images/advanced.png" width="600" alt="Advanced settings"/>

| Setting | What it does |
|---|---|
| **System controller list** | Shows if EmuMapper can read the console's own list of controllers. Some consoles hide an external controller behind a virtual one, and this list helps recognise it. |
| **Bluetooth lookup** | Another way to recognise hidden controllers. Only useful when the list above is **Unreadable**. |
| **Start with the console** | Starts EmuMapper when the console turns on. Automatic mode only. |
| **Export / Import settings** | Saves your settings, button layouts and added pictures to a file, or loads them back. |

### Debug

<img src="images/debug.png" width="600" alt="Debug settings"/>

Sends or saves a [report](#send-a-report) when something goes wrong.

---

## Something doesn't work

| Problem | Try this |
|---|---|
| The controller doesn't respond in the game | Leave the game, check that EmuMapper shows the controller, then start the game again. See also the notes on [your emulator](#emulators). |
| **Write failed** on the main screen | Open that emulator once, close it, then connect a controller again. If it stays, send a report. |
| An emulator is not in the list | It may be a version EmuMapper doesn't know yet. Send a report with its name. |
| The console is shown as an external controller | Choose it in **Settings › General › Built-In Controllers**. |
| Buttons are swapped | Change them in **Settings › Mapping**. |
| EmuMapper stops working in the background | Android may be closing it to save battery. Allow it to run in the background in Android's battery settings. |

### Send a report

1. Reproduce the problem.
2. Open **Settings › Debug › Send a report**.
3. Say what doesn't work, and leave your Discord name if you want an answer.

The report holds the state of the console, controllers and emulators, and EmuMapper's log. **Save a report** makes a file instead, if you prefer to send it yourself.

Contact: **fl.gs** on Discord.
