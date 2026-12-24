# Home Assistant Blueprints

Welcome to my collection of custom Home Assistant blueprints! 

I build and test these automations on my local Home Assistant instance (running on a Raspberry Pi 5 with Zigbee2MQTT and Thread integrations) to make smart home automation more practical, accessible, and tailored to everyday life. 

## 📋 Available Blueprints

| Blueprint | Description | File |
| :--- | :--- | :--- |
| **ADHD Toothbrush Tracker** | Unpredictable, persistent routine tracker to defeat notification blindness. | [`adhd_toothbrush_system.yaml`](adhd_toothbrush_system.yaml) |

<!-- FUTURE BLUEPRINT TEMPLATE (Copy and paste the row below into the table above when ready):
| **Blueprint Name** | Short description here | `filename.yaml` |
-->

---

## 🦷 ADHD-Friendly Brushing System (Morning & Evening)

Standard time-based reminders are easily dismissed, and if they fire at the exact same time every day, "notification blindness" sets in. To solve this, I built a system that adds unpredictability to the alerts and requires actual task completion to dismiss the routine.

### ✨ Key Features
*   🎲 **Randomized Delays:** The initial reminder doesn't fire exactly on the hour. It delays by a random window to break predictability.
*   ⏳ **Randomized Snoozing:** Hitting "Snooze" waits a random duration (e.g., between 4.5 and 5.5 minutes) rather than a fixed 5 minutes.
*   🔁 **Persistent Loops:** Snoozed notifications return until you brush, tap **Already Brushed**, or the tracking window ends.
*   🧹 **Auto-Clearing:** A qualifying brushing session clears the alert. The blueprint also clears it when the tracking window ends.

### When brushing counts

* **Both reminders on:** Tracking switches halfway between the two reminder times, including across midnight. With 09:00 and 21:00 reminders, morning runs from 03:00 up to 15:00, and evening from 15:00 up to 03:00. Brushing at 00:30 counts for the evening.
* **One reminder on:** Tracking starts six hours before the reminder and ends twelve hours after it. For a 21:00 reminder, brushing counts from 15:00 up to 09:00. A 09:30 brush won't cancel that evening's reminder.
* **Both reminders at the same time:** You get one reminder with the evening message and the single-reminder window.

### ⚙️ Prerequisites

This blueprint requires Home Assistant **2024.10.0 or later**. If you're upgrading from an older version, update Home Assistant before re-importing the blueprint.

1.  **A Home Assistant 'Toggle' Helper:** You will need an `input_boolean` helper (e.g., "Toothbrush Tracker") to act as the system's memory for the day.
2.  **The Home Assistant Mobile App:** Installed on your target notification device.
3.  **A Compatible Smart Toothbrush:** This blueprint requires a toothbrush that broadcasts its live active state over Bluetooth. 

**Supported Integrations:**

| Brand | Integration Type | Link |
| :--- | :--- | :--- |
| **Oral-B** | Core Integration | [Home Assistant: Oral-B](https://www.home-assistant.io/integrations/oralb) |
| **Oral-B Live** | Custom Component | [GitHub: oral-ha](https://github.com/thomasgregg/oralb-ha) |
| **Philips Sonicare** | Custom Component | [GitHub: philips_sonicare_ble](https://github.com/mtheli/philips_sonicare_ble) |
| **Laifen** | Custom Component | [GitHub: laifen_ble](https://github.com/UrbanTechIO/Laifen) |

*(Note: Batch-syncing brushes like Oclean are not supported as they rely on historical polling rather than live state broadcasting).*

### 📥 Import

Already installed? See [Appendix: Upgrading an existing installation](#appendix-upgrading-an-existing-installation).

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FCoatsyJnr%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fadhd_toothbrush_system.yaml)

---

## 🛠️ General Installation 

If you prefer to install any of these blueprints manually without using the My Home Assistant badge above:

1. Navigate to **Settings** > **Automations & Blueprints** > **Blueprints** in your Home Assistant UI.
2. Click **Import Blueprint** in the bottom right corner.
3. Paste the raw GitHub URL of the desired `.yaml` file.
4. Click **Preview** and then **Import**.

## 🤝 Feedback and Contributions

Feedback is always welcome! If you have suggestions for improving these automations, modifying the YAML logic, or find a bug, please feel free to open an issue or submit a pull request. 

## Appendix: Upgrading an existing installation

1. **Back up first.** Save a copy of the installed blueprint YAML and your existing automation's YAML, especially if you used **Override Morning Check Time** or **Override Evening Check Time**.
2. **Update in place.** In **Settings > Automations & scenes > Blueprints**, open the menu for the installed blueprint and select **Re-import blueprint**. For a manually installed or locally edited copy, [update the YAML at its existing path](https://www.home-assistant.io/docs/automation/using_blueprints/#updating-an-imported-blueprint-in-yaml) and reload automations. Merge any local edits you want to keep. Don't create a second automation.
3. **Check the new schedule.** Your existing automation keeps its toothbrush sensors, toggle helper, notification device, and reminder times. Saved check-time overrides are ignored; you don't need to remove them from YAML. Review [when brushing counts](#when-brushing-counts) and adjust the reminder times if the new windows don't fit your routine. Dismiss any old reminder still on your phone; its buttons won't control a new reminder.

**To roll back**, restore the previous blueprint at the same path and reload automations. If you also changed your automation settings, restore the saved configuration using the automation's **Edit in YAML** menu.

If you previously used **Take control**, your automation is no longer linked to the blueprint and won't update on re-import. Keep it as-is, or disable it before enabling a new blueprint-based automation to avoid duplicate reminders.

---
*Created by CoatsyJnr*