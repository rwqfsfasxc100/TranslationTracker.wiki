# Universal functions

These are functions of the tool that are intended for translators and modders alike.

## Importing/Opening a translation file

The import menu can be opened from the `Import` button on the top of the screen, which will open the file select dialogue. Locate the mod's directory.

<img width="263" height="93" alt="image" src="https://github.com/user-attachments/assets/12564a0d-0fd8-4805-9598-f04e7bebf1bd" />
<img width="454" height="247" alt="image" src="https://github.com/user-attachments/assets/ea32b944-626e-49f1-93aa-0d2bb5359bd2" />

Locate the mod's `REPLACE_TRANSLATIONS.gd` file. This is found within a directory with the name starting with `HEVLIB_`. 
These are the currently supported HevLib driver folders where the file can be found:
- `HEVLIB_EQUIPMENT_DRIVER_TAGS`
- `HEVLIB_MENU`
- `HEVLIB_MINERAL_DRIVER_TAGS`
- `HEVLIB_DRIVERS`

If the driver file exists, it should be the only file visible within this folder.

<img width="454" height="247" alt="image" src="https://github.com/user-attachments/assets/bfad0743-edf1-4330-8e42-48fa960b4c5f" />

If there isn't a `REPLACE_TRANSLATIONS.gd` file, or the mod does not have a driver folder at all, it likely is using an older csv-based translation system, usually located within a folder named `i18n`. If there are multiple files, you can select and import several translation files at the same time. NOTE: This tool generates a `REPLACE_TRANSLATIONS.gd` file, **please** let the mod author know as this will require changes to how the mod is built in order to work.

<img width="454" height="248" alt="image" src="https://github.com/user-attachments/assets/27e202cc-5250-4ab5-94bb-50ece7f0f6ae" />

Select the translation file and open it. This should import all translations and/or locales.

<img width="640" height="360" alt="image" src="https://github.com/user-attachments/assets/5e43de4a-9bd0-431d-9ea0-4dde87a8948e" />

## Exporting the translations

After you are done converting and/or updating translations, press the `Export` button on the top bar. This opens a file selection dialogue box, which should be in the last folder you opened.

<img width="348" height="248" alt="image" src="https://github.com/user-attachments/assets/9383248e-1f5a-42bf-8464-af8dd37c3438" />

If the mod already has a driver folder, save the file in there (which if the `REPLACE_TRANSLATIONS.gd` file already exists, it will ask you to overwrite it which you'll want to do). If it doesn't have the folder, save it elsewhere and please send it to the mod author to implement it.

<img width="358" height="248" alt="image" src="https://github.com/user-attachments/assets/f5fb8b03-154a-4d13-ae00-cf70da0eae52" />

## Adding a locale

If you are adding support for a new language for a mod, then chances are the translation file does not contain the locale you desire.
The dropdown box for the puppet locale will show you all currently supported locales. If the desired one exists, select it and continue.

<img width="873" height="145" alt="image" src="https://github.com/user-attachments/assets/171d5a24-6da2-4095-8b91-f8aa87a0d2f9" />

If it doesn't exist, press the `+` button on the right of the locale dropdown box. This should show a menu to add the locale.

<img width="216" height="80" alt="image" src="https://github.com/user-attachments/assets/06090ccb-5f72-4242-84f6-b6923efb728a" />

The dropdown box on the right lets you choose from all locales supported by the game on the tool's last upload date (which if it does not support a new one, expect support within a few days at most).

<img width="92" height="294" alt="image" src="https://github.com/user-attachments/assets/a51545d8-ae17-4375-beb1-047fc8f10acd" />

If you're adding a locale not supported by the base game, check [Godot's locale list](https://docs.godotengine.org/en/3.6/tutorials/i18n/locales.html) for a list of all locales that the engine supports. You can manually input the locale in the text box.

After adding the locale, make sure you have it selected and start adding text for each string.

## Updating translations

Outdated translations are marked by a yellow warning next to the string name. If these haven't been changed since they were imported, they may still show the warning even when it is correct.

<img width="363" height="45" alt="image" src="https://github.com/user-attachments/assets/2580f1b4-8aa6-4a14-badf-02561d01dca0" />

Translations can be approved in a number of ways. The first one is to click the warning, which will bring up a dialogue box asking you to make sure that the puppet locale's translation is up to date with the master. This is intended to be used only on imported translations, as the tool by itself cannot confirm the translation automatically.

<img width="343" height="231" alt="image" src="https://github.com/user-attachments/assets/a68894b8-040e-4024-91ad-93eb0bdc6a69" />

The second method is to have updated the puppet's translation, which the tool automatically assumes is the correct change.

If there are a large number of translations that are equivalent to the master locale, you can hold shift to select a large group of strings, or holding control which lets you select multiple individual strings at once.

<img width="410" height="51" alt="image" src="https://github.com/user-attachments/assets/6174f7e1-0fc3-4077-9387-d34cef980588" />

The dialogue that appears at the top of the list when selecting multiple gives you the option to select all or none of the strings, approve all selected strings with the `Accept` button, or delete the strings from the file (only recommended for modder use)

## Finding outdated or missing translations

Like mentioned in the previous section, outdated translations show with a yellow warning next to their name. However, missing translations (or those without a translation within the selected puppet translation) are shown with a red warning instead.

<img width="358" height="87" alt="image" src="https://github.com/user-attachments/assets/5f24a037-607f-4767-b13c-43a116653d62" />

On large mods with a translation size in the dozens, or even potentially hundreds or thousands, it can be difficult to scroll through them manually trying to find a specific string or condition. The tool provides a `Search Options` button at the top of the string list that lets you search and filter the displayed strings. Clicking on this button shows two buttons for filters. 

<img width="401" height="75" alt="image" src="https://github.com/user-attachments/assets/7790a3ea-4187-4e54-a882-ba840a0f1040" />
<img width="403" height="91" alt="image" src="https://github.com/user-attachments/assets/e0b9c4aa-f2a0-48eb-aa66-2a30a85bed31" />

The first button (`Search: ##`) handles the behaviour of the search bar. It has the following options:
- `Strings` - This option has search only check for the base string name within the search bar.
- `Translations` - This option has search only check for the contents of a translation across all locales
- `Both` - This combines `Strings` and `Translations`, making the search include both.

The second button (`Show: ##`) handles what condition the strings shown in the bar the translations have to be to be displayed. It has the following options:
- `all` - All translation strings will be shown, according to the current search and search options
- `only complete` - Shows only translation strings without any outdated or missing locales
- `only outdated` - Shows only outdated translation strings (yellow warning symbol)
- `only missing` - Shows only missing translation strings (red warning symbol)

# Modder-specific tools

> [!NOTE]
> If you are translating a mod, these functions can be ignored as they're intended for modders. As much as they are available to all users, they are unlikely to be useful for anyone translating a preexisting mod.

## Adding a translation string

Adding strings can be done through the `+` button on the top right of the translation string list.

<img width="467" height="161" alt="image" src="https://github.com/user-attachments/assets/b7936f64-2227-41e2-bc64-710f132f608a" />

This brings a popup where you input the desired string to create. You aren't able to have duplicate strings, so make sure the string isn't used elsewhere.

<img width="232" height="85" alt="image" src="https://github.com/user-attachments/assets/b2480209-8404-46e8-a626-6575b1f95e40" />

## Removing a translation string

Each translation string will have an `X` button on the right of it's entry. Pressing this will open a dialogue box asking if you want to continue with deleting it.

<img width="391" height="54" alt="image" src="https://github.com/user-attachments/assets/b9b60905-fb45-4f6a-85c4-d3164477f6ce" />

You can also delete en masse by selecting several translations, then pressing the delete button on the top of the list. This will also have a special warning to confirm deletion.

<img width="408" height="276" alt="image" src="https://github.com/user-attachments/assets/d04f76cf-a817-4c49-ab3a-eaa84e298b24" />

## Changing/swapping the master locale

If you intend on setting a different locale to act as the master locale, you have two options to swap it.

First, if the locale you want to swap to does not exist in the file, you can press the `+` button on the master locale, which will move the old master into the puppet slot and set the new locale as master.

<img width="296" height="52" alt="image" src="https://github.com/user-attachments/assets/2a912742-aa94-4be8-8826-33bc4aeb3ac9" />

Second, if the locale already exists, select it as the current puppet locale, and press the `<` button which would swap the selected puppet with the master.

<img width="395" height="50" alt="image" src="https://github.com/user-attachments/assets/309ff6d5-8f42-4c33-8218-bccfe0bba433" />

## Removing a locale

You can remove a puppet locale by having it as the selected puppet locale, and then pressing the `X` button to the right of the locale selector. This will ask you to confirm the deletion of the locale.

<img width="402" height="46" alt="image" src="https://github.com/user-attachments/assets/9b95d329-cbcd-417d-a3b4-9505a9629a1d" />

If the locale you are looking to remove is the master locale, you will need to swap it with a different locale first, then remove the newly-made puppet locale.
