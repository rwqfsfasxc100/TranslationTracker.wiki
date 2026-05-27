# The Interface

Getting to understand the interface of Translation Tracker can help make for an easy time using the tool

<img width="1024" height="529" alt="Screenshot 2026-05-26 09 20 00" src="https://github.com/user-attachments/assets/a1106593-3c1b-4573-86a8-745a543e7b01" />

This is the screen you'll see upon boot, and it'll have everything you'll need for writing translation strings, both for the modder's language as well as languages a mod is being translated into.

## Header Bar

<img width="1024" height="35" alt="Screenshot 2026-05-26 09 20 33" src="https://github.com/user-attachments/assets/c9ff9997-c5e1-45f8-b4e3-15ceab67e706" />

This bar contains general buttons used for starting translations,

* **Import** - opens a file selector, where you are able to import any pre-existing CSV-formatted (usually `.txt` files) or driver-formatted (`REPLACE_TRANSLATIONS.gd`) translation files. This isn't required, as you can drag and drop files into the application window to import them.
* **Export** - available when there's data to save, will let you export the translation file as a driver file, typically `REPLACE_TRANSLATIONS.gd`
* **Clear Translations** - will clear the entire state of the translation. If there's any unsaved data, it will prompt you if you want to continue.
* **_** - Minimizes the application.
* **□** - Toggles whether the application is maximized.
* **X** - Closes the application. If there's any unsaved data, it will prompt you if you want to continue.

Anywhere there isn't a button is a place you can used to click and drag the application around.

## Translation Strings

<img width="274" height="246" alt="image" src="https://github.com/user-attachments/assets/87913c50-7e58-4c91-8974-81f362bc2603" />

This section is where you'll be able to go through each individual translation entry for the game.

* **+** - Add a translation entry. Will prompt you for a name when pressed.
* **Search** - lets you search through all available entries.
* **Search options** - toggles a submenu that gives you options to filter the displayed entries.
  * **Search: <>** -  Lets you choose whether the search is for translation string names, their translation contents, or for both
  * **Show: <>** - Lets you choose which entries are visible. Available options to show: all entries, only up-to-date entries, only out-of-date entries, or only missing entries.

Each entry will have it's own set of options.

<img width="268" height="47" alt="image" src="https://github.com/user-attachments/assets/46330355-4dbf-40c4-99f9-4672c1317e78" />

Selecting the entry name will show it's strings, both for the master translation as well as any puppet translations.

* **X** - Removes the entry. Will prompt you to make sure you want to.

If there's any discrepancies between the string for the master locale and the selected puppet locale, a coloured checkmark will appear. If only a master locale exists, then these will not show.

* Yellow - The selected puppet translation has a translation string, but it has not been updated to the current master entry version. Usually caused by adding new translations, or importing older translations. The button can be selected after opening the translation to override this if it's correct anyway.

<img width="255" height="48" alt="image" src="https://github.com/user-attachments/assets/1be705dc-3c4d-4ed8-8cdb-6d7e5665856c" />

* Red - The selected puppet translation does not contain a translation string for the entry.

<img width="255" height="48" alt="image" src="https://github.com/user-attachments/assets/4de00846-aff6-463c-bd76-9af906f12886" />

## Master Locale

<img width="489" height="125" alt="image" src="https://github.com/user-attachments/assets/e1f3e4fd-5684-4be0-8467-8652a436d222" />

This part handles the translated string provided by the master locale.

* **+** - Adds a new locale and makes that the master locale, moving the old master locale to the puppet locales section

## Puppet Locales

<img width="489" height="151" alt="image" src="https://github.com/user-attachments/assets/56dae281-c833-4b0f-993b-8df72b0a6643" />

This part handles any secondary locales, as well as providing a way to select between multiple. Any issues with string entries will update whenever you switch between puppet locales.

* **+** - Adds a new puppet locale.
* **X** - Deletes the selected puppet locale. Will prompt for confirmation
* **<** - Swaps the current puppet locale and the master locale

## Configs

<img width="504" height="271" alt="image" src="https://github.com/user-attachments/assets/606d02e0-13d6-4052-946b-33febe4476a3" />

These are available for both master and puppet locales, and check against a config being valid to add the locale. ID, section, and entry needs to be filled out to be valid, and the config needs to exist in the mod config file for the logic to be ran.
* **Config ID** - Configuration ID (Usually mod name) for the mod to check for a config
* **Config Section** - Section within the configuration ID
* **Config Entry** - Config entry
* **Invert Logic** - Whether the config logic would be inverted (i.e. translation doesn't get added if the logic would return as true). Not required and defaults to false.
* **Copy these configs** - Copies the current config setup to an internal clipboard to make duplicating config setups easier
* **Paste configs** - Sets the current config to the config setup on the clipboard

If you are unfamiliar with this tool, I would personally try things to get a feel for how things work and how you would add, modify, and save translations. If you have any questions, feel free to join the [ΔV Discord](https://discord.gg/dv), where I am available to answer and help with anything.
