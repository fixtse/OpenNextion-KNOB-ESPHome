# Make the knob yours

[All guides](../README.md#find-your-guide) · [First-time setup](setup.md) · [Using the knob](knob-controls.md)

Open **Visit** on the knob's Home Assistant device page, or open the web address
shown on the knob. Use a phone or computer on a network that can reach it.
Settings stay on the knob after you save them.

## Add and arrange controls

1. Open **Display & actions** and select a slot. A slot is a place for one control.
2. In **Display**, click **Choose entity**. Search by name or room and select the Home Assistant item you want.
3. Give it a shorter **Display name** if you like, then click **Save slot**.
4. Use **Add slot** for more controls, up to **20**. Move controls earlier/later or duplicate one into an empty slot.

Start with a few favorites. Empty slots do not need to be filled. The main screen
shows readings as you browse, and the curved row of icons keeps the selected page
in the center. Press to open a control.

**Save slot** saves the selected control. **Save all** saves all changed slots.
Unsaved changes are marked; **Discard changes** restores the last saved version.
If a save fails, already saved slots stay saved and the others remain marked.
The browser can offer to recover an unsaved draft after a reload—still save your
work before closing it.

The **On your knob** preview shows live readings when available. Switch between
**Main screen** and **Opened entity** to see each layout. A new entity needs to be
saved before its readings can load.

## Press actions

Open a slot's **Press action** tab to choose what a short press does.

- **Default** keeps the control's usual behavior.
- **Choose action** lets supported controls run a Home Assistant script or automation.
- **No action** disables the custom press where supported.

For **climate** controls, Default keeps the normal heating/cooling mode control;
you can choose a script or automation instead. For **media players**, the custom
action runs when the player is idle; a loaded playing or paused track keeps
play/pause. Some controls need their own press behavior and do not allow an override.
Automation conditions still apply.

Enable **Show the returned value after pressing** to display a script's returned
`value` and optional `unit` as a brief popup. For automations, send the value back
using the knob's feedback action. This option is independent of turn feedback.
[Response examples](gesture-controls.md#press-action-results).

[Everyday press controls](knob-controls.md) · [Custom climate and turn actions](gesture-controls.md)

## Custom turn actions

In **Gestures**, choose separate actions for **Turn clockwise** and **Turn
counterclockwise**. These are ordinary turns. **Hold + turn** is a separate,
optional pair of actions. Assignments apply only while that control is opened;
browsing the main list still works normally.

For example, show a computer-volume sensor and make turning run the Home
Assistant script that changes your computer's volume. Choose an optional
**Feedback entity** to show the resulting value, and enable the brief popup if
you want a quick confirmation. Leave a gesture at **Default** to keep its usual
behavior. Advanced script responses and event routing are optional.

[Set up gestures and feedback, with desktop examples](gesture-controls.md)

## Playlists and stations

1. Choose a media player slot and open **Playlists**.
2. Click **Add playlist or station** and choose the script or automation that starts it.
3. Edit the friendly name if needed, arrange the entries and **Save slot**.

You can add up to **eight entries per player**. Set the intended player and music
source in the Home Assistant action itself; adding a row does not create a music
playlist in Home Assistant.

On the knob, open the player, hold until **Release now / Open playlists** appears,
then release. Turn through the Settings-style list and press your choice. The
knob sends the action and **returns to the player automatically**. A checkmark
means the request was sent; the player may take a moment to start.

[Media controls and holding gestures](knob-controls.md#music-and-playlists)

## Sensors and graphs

Choose a sensor slot and open **Display**. Keep **Value** for a simple reading,
or choose **12-hour graph when opened** for a numeric sensor. The main screen
still shows its current value. Graphs use Home Assistant's recorded statistics
where available; otherwise they show readings collected since the knob started.
Some sensors do not have recorded statistics. Gaps stay empty, and locally
collected history is lost on restart.

Add a **Secondary entity** for a second piece of information beneath the main
reading. **Secondary text** can turn that reading into a useful sentence:

| Write this | What it shows |
| --- | --- |
| `{value} {unit}` | The secondary reading and its unit |
| `Resets {relative}` | A relative time for a date/time entity |
| `Resets {relative} ({time})` | Relative time plus the clock time |
| `Next: {date}` | A date using your chosen format |
| `{datetime}` | Both the date and time |

For example, show remaining allowance as the main sensor and its reset time as
the secondary entity. Secondary text replaces the usual name below the reading.
Missing data is shown explicitly rather than as a made-up reading.

## Timers without clutter

Use **Add timer** under **Timers** (below the slot list) to add a Home
Assistant timer or a supported voice/speaker timer sensor without a carousel
page. Its automatic popup and the timer screen still show it. It uses one slot
(of up to 250), placed after the carousel slots, and is saved with **Save slot**
or **Save all**. Choosing a
timer that is already in the carousel moves it to **Timers**. To show a timer
in the carousel instead, add it to a slot with **Choose entity**.

The **Timers** list also shows the **Timer feeds** of the Room Companion
integration (0.8.0 or newer), marked **Home Assistant feed**: Zero profiles,
voice satellites' **Timer feed** sensors (`sensor.<device>_timer_feed`) and
other sensors in the
[timer feed format](https://github.com/fixtse/ha-room-companion/blob/main/docs/display-feeds.md).
The list and the integration's option (**Settings → Devices & services → Room
Companion → Configure → Timer feeds**) stay in sync both ways: choosing a feed
sensor with **Add timer**, or removing a feed, changes it in Home Assistant at
once, and feeds chosen in Home Assistant appear here within seconds. The knob
shows up to four feeds; they use no slots. Timers registered on the knob
before this sync that are feeds (or the integration's countdown of a feed) move
to the integration automatically the next time the page opens with Home
Assistant connected and nothing unsaved.

**Remove slot** (next to **Duplicate into empty slot**) deletes the selected
slot and moves the later slots up, so the carousel keeps no empty gap; removing a
timer works the same way. **Clear** only empties the slot's entity. Save with
**Save all**.

The knob supports Home Assistant `timer.*`, Room Companion integration timer
feeds, and Google Home integration timer sensors. Ordinary text sensors are not
automatically treated as timers.

Ringing timers take priority and wake the display even during sleep, followed by
the nearest running timer and paused timers. Active timers appear while browsing,
or after ten idle seconds on an opened control. Turn to return to browsing; an
active timer can return after ten idle seconds. For voice satellite timers, a
short press pauses/resumes the next timer or stops a ringing alarm (via
`button.<device>_stop_timer_alarm`), and a ~1 s hold cancels the next timer.

## Assist display for an external voice satellite

The knob has no microphone or speaker, but it can display live Assist
conversations (*Listening…*, *Thinking…*, *Speaking…*, what was heard, and the
reply) from an external ESPHome voice satellite:

1. Use the [esp-ota](https://github.com/fixtse/esp-ota) firmware on a Voice PE
   or ReSpeaker Lite satellite, or add the shared feed packages to your own
   ESPHome voice satellite YAML:

```yaml
substitutions:
  # C++ expression that is true while the satellite's microphone is muted
  # (for example "id(master_mute_switch).state" on Voice PE,
  # "id(mic_mute_switch).state" on ReSpeaker Lite, or "false" if unused).
  assist_display_muted: "false"

packages:
  room_companion_feeds:
    url: https://github.com/fixtse/esp-ota
    ref: main
    refresh: 0s
    files:
      - configs/common/assist-display.yaml
      - configs/common/timer-feed.yaml
```

   Your satellite YAML needs `voice_assistant` with `id: va`, announcement
   `media_player` with `id: external_media_player` (for `assist-display.yaml`),
   and a `switch` with `id: timer_ringing` (for `timer-feed.yaml`). Expose a
   template button named `"Stop timer alarm"` (`button.<device>_stop_timer_alarm`)
   if you want the knob to silence a ringing alarm.
2. In Home Assistant (Room Companion integration **0.5.1** or newer), open
   **Settings → Devices & services → Room Companion → Configure**:
   - Select `sensor.<device>_assist_display` under **Assist activity feeds** to
     create `sensor.<device>_activity`.
   - Select `sensor.<device>_timer_feed` under **Timer feeds** to create a
     countdown sensor for your timer slot.
3. On the knob's configuration page, open **Device settings → Assist display**,
   choose `sensor.<device>_activity`, set how long replies stay on screen
   (1–30 s) and whether to show the shrinking countdown ring, then **Save device
   settings**.

Turn the knob to scroll long replies and keep them on screen; press to dismiss.

## Display and idle screen

Open **Device settings**, make your choices, then **Save device settings**.

| Setting | Choose what suits you |
| --- | --- |
| Screen brightness | 10–100%. Saving brightness turns the screen on. |
| Knob sensitivity | Fast, Balanced or Fine. |
| Standby after | How long to wait before the automatic idle view, from 1–900 seconds. |
| Automatic idle screen | Allow it from the main screen only, from any screen, or never automatically. |
| Idle screen | **Clock** is the default. **Playing media** shows an actively playing configured player from the main carousel, with the clock when stopped. |
| Standby weather | Choose the weather entity used by the standby display. |
| Date and clock | Choose day/month order, named months, 12/24-hour time and optional AM/PM. |
| Media progress ring | Pick a preset or your own color for playback and timer rings. |

The media idle view uses a player already configured on the knob. Timers and
scheduled sleep keep priority. Turn or press to leave the idle view before using
the underlying control.

### Scheduled sleep

Enable the sleep schedule, choose its start/end times, and set how long to wait
before switching off the screen during those hours. The schedule uses Home
Assistant's clock. Matching start/end times mean all day. This is separate from
the idle clock/media view.

## Reminders and calendar messages

Home Assistant automations can show a message over the current view, such as
“Take the washing out” or “Meeting in 10 minutes.” No display slot is needed.
Press to dismiss it, or turn to scroll longer text. A normal reminder lasts
60 seconds; an automation can choose a different duration or keep it until dismissed.

Timer popups take priority. Messages wait during setup, scheduled sleep or when
the screen is deliberately off. Only the latest message is kept.

[Create a reminder or calendar popup](display-notifications.md)

## Presets

A preset is a named set of controls: every slot's entity, display name, icon,
press and turn actions, playlists and sensor choices. Keep one for each room,
time of day or person, and switch between them without restarting the knob.

Presets live in the **Preset** card above the slot list in **Display & actions**.
It starts collapsed and shows what you are editing: **On the knob** (marked
**Live**) or a preset's name. Click it to expand; the knob page remembers your
choice in this browser.

- **Save as preset** (while editing the knob) stores the knob's saved controls
  under a name. Unsaved slot changes are not included.
- **+** starts a new, empty preset. Add controls, then **Save all** to create it.
- Choose a preset from the list to edit its slots. While a preset is selected,
  **Save slot** and **Save all** store the preset only; the knob does not change.
- **▶ Apply** replaces the knob's controls with the selected preset. Only the
  slots that differ are rewritten, and controls you no longer use are released
  from memory. Save the preset's changes before applying it.
- The pencil and bin buttons rename and delete the selected preset.

Up to **8** presets fit on the knob. **Active** marks the preset the knob's
controls currently match. Editing a slot on the knob by hand afterwards marks the
controls as **Custom** until you apply or save a preset again.

### Switch presets from Home Assistant

The knob adds a **Preset** select to its Home Assistant device. Choose an option
to switch, or use it in automations and dashboards:

```yaml
action: select.select_option
target:
  entity_id: select.onx2424g013_dbbc54_preset
data:
  option: Evening
```

The knob also provides three actions. Replace the device prefix with yours:

```yaml
action: esphome.onx2424g013_dbbc54_apply_preset
data:
  name: Evening
```

`save_preset` saves the current controls under `name` (replacing a preset with
the same name) and `delete_preset` removes one. The select shows **Custom** when
the controls match no saved preset. When the list of presets changes, Home
Assistant reconnects to the knob briefly so the select shows the new options.

## Home Assistant connection

The **Home Assistant** section lets your browser sign in to search entities and
sync their icons. This is separate from adding the knob's ESPHome integration.
Enable **Allow the device to perform Home Assistant actions** in that integration
so the knob can control devices.

The status strip shows three different connections: reaching the knob, the
knob's connection to Home Assistant, and browser sign-in. Use **Refresh entity
list** after changing an icon or name in Home Assistant. **Retry knob entity
states** asks for fresh readings without restarting or replaying old commands.

[Connection troubleshooting](setup.md#if-something-does-not-work) · [Icons and album art](icons-and-media.md)

## Backups and diagnostics

In **Backup & diagnostics**, click **Download saved configuration** before making
large changes. Backups include saved controls, names, press/turn actions,
playlists, sensor display choices, saved presets and device settings. They
exclude credentials.

**Import configuration** opens a backup as an unsaved draft. Review it, then save
slots and device settings separately to apply it. Importing alone does not change
the knob. Older supported backups receive defaults for newer settings.

When a backup contains presets, the knob offers to restore them right away.
Presets with the same name are replaced; other presets on the knob are kept.
Restoring presets does not change the current controls.

**Download diagnostics** provides firmware, uptime and connection information
for troubleshooting, without entity names, addresses or credentials. After a
crash, its `last_event_before_boot` entry is named `panic` and lists the crash
address and backtrace, even if the knob returned to its previous firmware. Wireless
updates are available through the **Firmware Update** entity in Home Assistant.

## Display orientation

For the ONX2424G013, choose **Device settings → Display orientation** and save.
Supported hardware orientations are **0°**, **90° clockwise**, **180°**, and
**270° clockwise (90° left)**, relative to the default mounting position. The
setting applies immediately to every device screen, persists after reboot, and
is included in configuration backups. Knob direction is unchanged.

This writes the GC9A01-compatible panel's MADCTL address-order register without
software framebuffer rotation. Fine rotation adds a software correction from
−25° to +25° in one-degree steps.
Positive angles turn the content clockwise; zero disables the correction.
The webpage preview remains upright as a content preview, independent of mounting.

References: [ONX2424G013 specifications](https://open-nextion-app-store.nextion.tech/devices/onx2424g013/)
and [GC9A01A hardware rotation implementation](https://github.com/adafruit/Adafruit_GC9A01A/blob/main/Adafruit_GC9A01A.cpp).

## Clock seconds and connected sleep

Device settings are grouped into Screen & controls, Clock & idle screen,
Media & ring appearance, Notifications, and Sleep & wake.

Under **Clock & idle screen**, enable **Show seconds around the clock edge** to
fill the edge ring once each minute. It is off by default and needs a valid
Home Assistant time. The shared **Ring color** also applies to clock seconds,
notification expiry, numeric values and media playback.

The Home Assistant **Low Power Sleep** switch keeps the device reachable while
sleeping the display panel, switching off the backlight, pausing LVGL rendering
and enabling Wi-Fi modem power saving. Turn the switch off or press the knob to
wake. The wake press is consumed and does not trigger an entity action. Turning
the display light on also leaves this mode. Rebooting starts awake.

This is connected low-power sleep, not ESP32 deep sleep: Home Assistant can wake
it because Wi-Fi remains active. Actual power savings depend on the hardware and
network and have not been measured. Your existing sleep schedule still controls
screen-only sleep; automate the Low Power Sleep switch in Home Assistant for a
night-time power-saving routine.
