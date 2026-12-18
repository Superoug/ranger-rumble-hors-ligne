# Ranger Rumble Offline

**English** · [Français](README.fr.md)

Keep playing *Ratchet & Clank: Ranger Rumble* after its servers close on May 1, 2027.
Windows and macOS, in English, French, Spanish, German, Italian and Portuguese.


**Installing Python 3.15 beforehand is recommended.**


## iPhone, Android and computer

- **The save copy works on iPhone or iPad only.**
- **The offline game runs on Android, and on iPhone and iPad (trial).**
- **A save copied from the iPhone carries on in the offline game.**
- **The offline game also runs on a Mac with an Apple chip and on Windows 10 or 11 (first version,
  may be very unstable).**

## What the tool does

The launcher has an **Android** section and an **iOS** section, with the same four tools:

1. **Copy the save** (iPhone and iPad, before May 1, 2027): scan a QR code, install a profile, open
   the game. The tool keeps your save and the game's data. On Android there is nothing to copy:
   the game starts from a new game.
2. **Build and install**: builds the offline game from your official 1.10.4 game, with your save or a
   new game. Android: installed by cable. iOS: an IPA installed with Sideloadly.
3. **Edit a save**: heroes, levels, weapons, skins, medals, currencies, stats. From a file, a copy or
   the phone itself.
4. **Update the game**: a new game version over the old one, without losing progress. The offline
   game announces new versions in its Inbox.

The **Computer** section prepares and plays the game on the Mac or Windows PC itself (see
[Mac and Windows](#mac-and-windows-first-version)).

The launcher itself updates from **Settings > Updates**.

Deleting the game also deletes its save.

## What's new compared to the original game

The whole game works offline: shop, missions, events, Ranger Road, friends.

**Heroes**

- 7 new heroes: Molly, Helen, Terry, Crumby, Chance, Flare and Nakari.
- Rivet (a mod, not a character planned by the developers).
- Nakari costs 750 Raritanium.
- The new heroes are on the Ranger Road.
- Orbs for each new hero, in the shop or in Reebos. They stop once the hero is at max level.

**Weapons**

- Two kinds: main weapons and gadgets.
- Every weapon and gadget can be equipped on every hero.
- Weapons and gadgets unlock on the Ranger Road.
- New weapon: the Scorpion Flail.
- The home screen shows the hero's weapons again.
- Weapons and gadgets go up to level 10 again.

**Modes and events**

- Bolt Rush, co-op and solo.
- 16-player Battle Royale: turn on "Prototype maps and modes" in the game's settings.
- The Mrs. Zurkon and random weapon events, as the developers planned them.

**Playing together**

- Friends on the same Wi-Fi show up in the friends list: invitations and squads of 3.
- Remote play with a squad code, up to 3 players.
- Squad battles in every mode except Mob Rush.

**Shop and rewards**

- Plan offers in Qredits, Qredits exchanged for Raritanium.
- More Raritanium in the daily rewards (days 3 and 7).

**Other**

- An artbook in the game's menu: game pictures, concept art, map layouts.
- Four difficulty levels: easy, normal, hard, ultra hard.
- A new language: Polish.

## Install

1. Download `Launcher_Ratchet_Ranger_Rumble.zip` from the latest version (**Releases** tab) and
   unzip it.
2. **Windows**: the first time, double-click `Lancer (Windows).bat`. It installs what is needed and
   adds the "Launcher Ratchet Ranger Rumble" shortcut to the Desktop.
   **Mac**: open "Launcher Ratchet Ranger Rumble". If the Mac refuses: System Settings > Privacy &
   Security > Open Anyway.
3. The first start takes a few minutes (Python is downloaded if missing). Step-by-step help:
   `Read me.txt`.

**Installing Python 3.15 beforehand is recommended.**

You also need the official 1.10.4 game (`.xapk`, `.apkm` or a complete `.apk`), 5 GB free, and a
64-bit Android phone or tablet (Android 7.1 or newer), an iPhone or iPad, or a Mac or Windows PC.

## iPhone and iPad (trial)

Same tools as Android, in the launcher's **iOS** section. Only the install and the access to the
phone's save change.

You need: [Sideloadly](https://sideloadly.io) (free), an Apple Account (a free one works) and a USB
cable.

**Build and install**
1. iOS > **Build and install**: choose the official game 1.10.4 and a save (or **New game**), then
   **Prepare for iPhone**. The IPA is made next to the Android APK.
2. Install Sideloadly. Plug the iPhone in, unlock it, then tap **Trust**.
3. On the iPhone: Settings > Privacy & Security > **Developer Mode**: turn on, then restart.
4. In Sideloadly: drop the IPA, choose the iPhone, enter your Apple Account, then **Start**.
5. On the iPhone: Settings > General > VPN & Device Management > your Apple Account > **Trust**.
6. Open Ranger Rumble. Everything runs on the iPhone, offline.

With a free Apple Account, the app stops after 7 days: do step 4 again. Progress is kept.

**Edit the iPhone's save**
1. Open the game once, then close it. Plug the iPhone in.
2. Finder (Mac) or the Apple Devices app (Windows) > the iPhone > **Files** > Ranger Rumble: drag
   `sauvegarde_actuelle.msgpack` to the computer.
3. iOS > **Edit a save** > **The iPhone** > **Choose the file**, then make your changes.
4. **Send to the iPhone**: close the game. In the same Files tab, expand Ranger Rumble, delete the
   `.msgpack` file in it, then drag in the file the launcher shows (`a_importer.msgpack`). Open the game.

**Update the game**
iOS > **Updates** > **Update the game**, then step 4 again. Progress is kept.

## Mac and Windows (first version)

The game runs on the computer itself, in the launcher's **Computer** section. First version for
computers: the game may be very unstable.

You need: a Mac with an Apple chip (M1 or newer), or Windows 10 or 11 in 64 bits.

1. Computer > **Prepare the game**: choose the official game 1.10.4 and a save (or **New game**).
   A few minutes, only once.
2. **Play**: with keyboard and mouse.
3. **Inject the save**: the game takes another save at its next start, without preparing it again.
   The current progress is kept in the copies.

The save editor is also in the Computer section. Windows: the **Start in full screen** option.

## The official game

**Each player provides their own official copy of the game (1.10.4)**, and the tool changes it on
their computer.

Fan project, not affiliated with Sony Interactive Entertainment, Insomniac Games or Oh BiBi.
*Ratchet & Clank* is a trademark of Sony Interactive Entertainment LLC.
