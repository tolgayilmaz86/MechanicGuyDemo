# MechanicsGuy

**Tell it what the car does. It tells you what to change.**

MechanicsGuy is a free setup assistant for sim racers on Windows. It is an overlay next to your sim. You click where the car understeers or oversteers, and you get a ranked list of setup changes. You do not need telemetry or engineering knowledge.

[![Version 0.13.0](https://img.shields.io/badge/version-0.13.0-b00a0a?style=for-the-badge)](../../releases/tag/v0.13.0)
[![Downloads](https://img.shields.io/github/downloads/tolgayilmaz86/MechanicGuyDemo/total?style=for-the-badge&color=2b4d77)](../../releases)
![Windows 10 and 11](https://img.shields.io/badge/Windows-10%20%7C%2011-2b4d77?style=for-the-badge)

### [⬇ Download MechanicsGuy 0.13.0](../../releases/tag/v0.13.0)

One file. No installation. No account.

<p align="center">
  <img src="screenshots/demo.gif" width="450" alt="Demo: select oversteer at the corner exit, read the changes, and see the changed garage values">
</p>

## New in version 0.13

- **Conditional changes:** a short text below the change tells you when to use it.
- **Conflicting changes:** if two symptoms need opposite changes, the app shows both directions and the symptom for each.
- **Combined test:** for one pair of symptoms, the app gives you steps to do together.
- **More recommendations:** the built-in guide has 208 in place of 173.

## New in version 0.12

- **iRacing link:** your real setup values are next to each recommendation, and the app marks some changes as done.
- **Car classes:** GT3 uses the item names of the iRacing garage.
- **Suggested session names** from your car and track.
- **OPTIONS** button for the display options, the game link, the car class and your own guide.

## Is this you?

- "The rear slides when I go on the throttle. Is that the springs, the anti-roll bar or the differential?"
- "I changed five things, and now I do not know which one helped."
- "I bought a setup, but it does not fit my driving."

MechanicsGuy gives you a place to start, an order to follow, and a record of what you changed.

## How it works

### 1. Drive, and notice what the car does

Drive some laps. Notice where the problem is: at the entry, at the apex or at the exit, and in slow or fast corners.

### 2. Click what you feel

Select understeer (**US**) or oversteer (**OS**) for the corner phase and the speed. Use **Snap** if the car changes from one to the other in the same corner.

<img src="screenshots/turn_based_us_os_diagnosis.png" width="450" alt="Grid with corner phases and speeds. The selection is oversteer at the exit of slow corners">

Is the problem not in one corner phase? The **General** tab has 10 more symptoms, for example braking instability, wheelspin, kerbs and tire temperatures.

### 3. Read the ranked list

Each change has a direction and a number. Start with the lowest number. Notes and hints tell you why a change helps and what to look out for.

<img src="screenshots/recommendations_view.png" width="450" alt="Ranked setup changes for the front and the rear with values from the garage">

### 4. Change one or two items, and test again

Make the change in the garage and drive again. The list shows what you did. Save the session, and continue on another day.

## Works with iRacing

Start iRacing, and MechanicsGuy connects without any configuration.

- **Your real setup values** are next to each recommendation.
- **Before and after:** change the rear spring, and you see `170 > 160 N/mm`.
- **Automatic check marks** for items such as spring rate, wing angle, diff preload and brake bias. You set the mark for the other items.
- **GT3 names from the garage,** such as *ARB blades* and *Bump rubber gap*. The app hides items that GT3 cars do not have.
- **Session names** from your car and track, for example *BMW M4 GT3 EVO - Nordschleife*.

**The app only reads.** It cannot change your setup, and it does not send your data to anyone. You can switch the link off in **OPTIONS**.

**Do you drive another sim?** The diagnosis and the recommendations work without a connection. Select the car class **Generic** to see all items of the guide.

## Features

| | |
| --- | --- |
| **Ranked recommendations** | The built-in guide has 208 recommendations for 66 setup changes. [Read the guide](SETUP_GUIDE.md) |
| **Full car** | Springs, anti-roll bars, dampers, ride height, wing, differential, tires, camber, toe, brake bias, ABS and TC |
| **Progress** | Check marks and step counters for each change |
| **Sessions** | Save, load and delete sessions by name |
| **Corner technique strip** | Nine reminder cards for the top of your screen, from braking point to corner exit |
| **Made for an overlay** | Always on top, adjustable opacity, choice of monitor, follows the scale setting of Windows |
| **Light** | It draws after you use it, and it waits while you drive |
| **Your own guide** | Load a JSON file with the recommendations of your team |

<img src="screenshots/corner_technique_strip.png" alt="Corner technique strip with nine cards">

## More screenshots

<details>
<summary><b>Complete overlay</b></summary>
<br>
<img src="screenshots/main_window.png" width="450" alt="Complete overlay">
</details>

<details>
<summary><b>Notes, hints and step counters</b></summary>
<br>
<img src="screenshots/hints_and_notes_per_setup_setting.png" width="450" alt="Recommendations with an open note, a hint and step counters">
</details>

<details>
<summary><b>General symptoms</b></summary>
<br>
<img src="screenshots/general_instability_diagnosis.png" width="450" alt="General tab with ten symptoms">
</details>

<details>
<summary><b>Options</b></summary>
<br>
<img src="screenshots/options_popup.png" width="325" alt="Options for notes, steps, hints, game link, car class and setup guide">
</details>

<details>
<summary><b>Save and load sessions</b></summary>
<br>
<img src="screenshots/save_session_feature.png" width="350" alt="Save a session with a suggested name">
<br><br>
<img src="screenshots/load_session_feature.png" width="400" alt="List of saved sessions">
</details>

<details>
<summary><b>Built-in help</b></summary>
<br>
<img src="screenshots/help_popup.png" width="440" alt="Help popup">
</details>

_The pictures show version 0.12.1 with example values._

## Quick start

1. Download `MechanicsGuy.zip` from [version 0.13.0](../../releases/tag/v0.13.0) and extract it.
2. Start `MechanicsGuy.exe`. The overlay opens at the right side of your main monitor.
3. Set your sim to borderless or windowed mode. Windows cannot show an overlay on top of exclusive fullscreen.
4. Press `Ctrl+Shift+M` to collapse or expand the overlay while you drive.

To use another monitor, click the **?** button and select it there.

> Windows SmartScreen can show a warning, because the app does not have a code signature. Click **More info** and then **Run anyway** if you downloaded the app from this page.

## Tips for better results

- Work on one problem at a time.
- Change one or two items, and then drive some laps.
- Compare lap times and your feeling. Keep only the changes that help.
- The arrow shows the effect, not the number. On some cars, a higher anti-roll bar or TC number has the opposite effect. Check the manual of your car.

## Make your own guide

The recommendations come from a JSON file, so you can write your own and share it with your team. Click **OPTIONS**, and then **Load JSON file...**. **Use built-in** restores the original guide.

To start from the built-in guide, download [`guide.json`](guide.json) and give your copy a different name. Do not put a file with the name `guide.json` next to the app, because the app then uses it in place of the built-in guide, also after an update.

<details>
<summary><b>Small example that works</b></summary>

```json
{
  "version": "1.0",
  "title": "My team guide",
  "troubleshooting": {
    "issues": {
      "oversteer": { "desc": "The rear slides." }
    },
    "recommendations": [
      { "issue": "oversteer", "phase": "exit", "speed": "low", "setupchangeid": "rear_spring_softer", "priority": 1 }
    ]
  },
  "recommendationDefinitions": {
    "rear_spring_softer": {
      "section": "rear",
      "item": "Spring Rate",
      "change": "- (softer)",
      "note": "Change one step at a time.",
      "hint": "A softer rear spring gives more traction at the exit."
    }
  }
}
```

</details>

## Troubleshooting

<details>
<summary><b>I cannot see the overlay</b></summary>

- Press `Ctrl+Shift+M`. The overlay can be collapsed to a small button.
- Set your sim to borderless or windowed mode.
- Look at your other monitors.

</details>

<details>
<summary><b>The game link shows no game</b></summary>

- Join a session. The iRacing menu alone gives no data.
- Open **OPTIONS** and make sure that **Game link** is on.
- Check the file `Documents\iRacing\app.ini`. `irsdkEnableMem` must be `1`. For the setup values, `irsdkLogSetup` must also be `1`.

</details>

<details>
<summary><b>The hotkey does not work</b></summary>

- Another app can use `Ctrl+Shift+M`.
- Click the overlay, and then press `Alt` two times quickly.

</details>

<details>
<summary><b>The app does not start</b></summary>

- Read the message. It shows the reason.
- Update your graphics driver.
- Look at the log file in `%LOCALAPPDATA%\MechanicsGuy\logs`.

</details>

## What comes next

- Game link for more sims
- Recommendations for a specific car and track
- Setup history with lap times

Do you have an idea, or did you find a problem? [Open an issue](../../issues). Tell us the car, the track and what the car did.

## Support the project

MechanicsGuy is free. If it helps you find time, you can buy me a coffee.

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-support%20development-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/tlgylmz)

You can also star this repository and show it to your league. That helps other drivers find it.

---

_MechanicsGuy is an independent project. It has no connection to iRacing or to a car manufacturer. All names belong to their owners._
