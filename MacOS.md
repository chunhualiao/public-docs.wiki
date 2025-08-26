
## Windows Keyboard: Home and End Key



For the built-in macOS Terminal (Terminal.app):
Open Terminal and go to Terminal > Settings... (or Preferences...).
* Select the Profiles tab and choose the profile you use (e.g., "Basic").
* Click on the Keyboard sub-tab.
* In the list of keys, find the "home" key.
* If it's not there, click the + button to add it. Select "home" from the "Key" dropdown.
* Double-click the "Action" column for the "home" key.
* Change the action to "Send Text".
* In the text box, type the escape sequence \001.

Press Enter and close the settings window.

You can fix it using the same method:
* The standard shell command for "end of line" is Control + E.
* The character sequence for Control + E is \005.

## Disabe clicking desktop to hide all windows

https://www.perplexity.ai/search/c451cd26-9640-4368-a57f-8ef7ae835f9a#0

In macOS Sonoma and newer, clicking the desktop background can hide or minimize all open windows to reveal the desktop. If you find this behavior disruptive, you can easily turn it off.

Steps to Disable the Feature:
* Click the Apple logo in the top-left corner of your screen.
* Select System Settings.
* In the sidebar, choose Desktop & Dock.
* Scroll to the Desktop & Stage Manager section.
* Find the option labeled Click wallpaper to reveal desktop (or similar wording).
* Change the dropdown from Always to Only in Stage Manager.

This will restore the previous behavior: clicking the desktop will no longer hide or minimize your open windows, unless you are actively using Stage Manager.

copy to Finder -> Applications
* try to open it once

Check Security & Privacy Settings:
* In some cases, you might need to adjust your Security & Privacy settings.
* Go to System Settings (or System Preferences).
   * Click "Privacy & Security."
   * In the "Security" section, you might see a message about the blocked app. You may have the option to "Open Anyway."
