# FIFA Street for iPhone and iPad · Build your own IPA

Build **FIFA Street** (Xbox 360, 2012) as a native iOS app from your own disc. GitHub supplies the Mac, so you can start the build from a phone. No emulator and no JIT.

**[Open the phone build guide](https://ibuhs.github.io/xbox360-ipa/#FSTREETiOS)** · [Create a private copy](https://github.com/ibuhs/xbox360-ipa/generate) · [FIFA Street on PortLibrary](https://portlibrary.com/port/fifa-street-ios/)

The port is the work of [ibuhs](https://github.com/ibuhs/FSTREETiOS). This repository is the [xbox360-ipa](https://github.com/ibuhs/xbox360-ipa) builder with FIFA Street already selected. The game files have to come from a disc you own.

## What you need

- A free GitHub account
- Your Xbox 360 disc as a full, unpacked ISO image
- An iPhone or iPad on iOS or iPadOS 26 or later, which the Metal renderer needs
- Your own signing or sideloading tool

| Field | Value |
| --- | --- |
| Region | USA and Europe |
| Media ID | `78AA9072` |
| Title ID | `4541097B` |
| Version | 0.0.0.3 |
| Languages | English, French, German, Spanish, Italian |

Other revisions are refused, because the files are checked by SHA-256. This is the 2012 game with Lionel Messi on the cover. FIFA Street 3 is a separate port.

## Build

1. **Create a private copy.** Make a new repository from the [builder template](https://github.com/ibuhs/xbox360-ipa/generate) and choose **Private**. The build does not run in a public repository.
2. **Prepare the game.** In your copy, open **Actions → 1. Prepare game → Run workflow** and enter `FSTREETiOS`. This imports the port and creates a draft release.
3. **Get the three files.** Open the [phone build guide](https://ibuhs.github.io/xbox360-ipa/#FSTREETiOS), tap **Choose ISO from Files** and pick your disc image. The page reads the image on your device and does not upload it. Keep the file names exactly like this:
   - `default.xex`
   - `fifadllzf.xex.dll`
   - `footballcompengzf.xex.dll`
4. **Start the build.** In your copy, open **Releases** and edit the `game-input` draft. Attach all three files in the **Attach binaries** box and wait until every upload has finished. Then choose **Publish release**. The build starts by itself.
5. **Download your IPA.** Open **Actions → 2. Build unsigned IPA**, select the finished run and download **unsigned-ipa** under **Artifacts** within three days. Unzip it once.

Our own run took about four and a half minutes. macOS runners use up the included Actions allowance faster than Linux ones, so check your [Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions) first.

## Install and play

1. Sign the IPA and install it.
2. Copy your disc image into the app's Documents folder. Name it exactly `FIFA Street.iso`, with the space.
3. Open **FIFA Street** from the Home Screen.

Use a gamepad if you can, because the tricks need the right stick. The touch controls work too: tap **Layout** to move the buttons.

## Status

These are the results ibuhs reports for the port. A build made on GitHub may behave differently.

| Area | State |
| --- | --- |
| Menus | Title screen, main menu and Hit the Streets work |
| Matches | 5-a-side was played on an iPhone Duo. A full match to the final whistle has not been played |
| Frame rate | 60 FPS in matches on an iPhone Duo, the game's cap. Menus run at 30 FPS |
| Not tried yet | World Tour, Panna Rules, Futsal, Last Man Standing, Custom Match, My Squad, Practice Arena |
| Online | Not available |

The first match load can pause for a moment while new shaders are compiled. If the crowd shows up in the wrong colour, turn **Background shader compilation** off in the settings and open the game again. The [port's own README](port/README.md) covers controls, settings, performance and technical details.

## If something goes wrong

| Problem | What to do |
| --- | --- |
| A file is missing in the guide | Choose the full ISO, not an archive or an extracted folder |
| "Different game revision" | Compare the media ID of your disc with the table above |
| The build stops at the file check | Check that all three files are listed under the `game-input` release with their original names. Add the missing one, then choose **Re-run jobs** |
| No build after publishing | Check that your copy is private, then run **2. Build unsigned IPA** on `main` |
| The app does not find the game | Check that the disc image is in the app's Documents folder and is named exactly `FIFA Street.iso` |

## Keep game files private

The three program files and the finished IPA contain the game's code. Keep them in your private copy, and never attach them to a public repository, an issue or a chat.

## Credits

- Port and builder: [ibuhs](https://github.com/ibuhs)
- Recompilation: [ReXGlue](https://github.com/rexglue/rexglue-sdk)
- Metal renderer: based on XeniOS and Xenia

The imported files keep their original notices. FIFA Street and all related names belong to their respective owners. This project is not affiliated with them, Microsoft or Apple.
