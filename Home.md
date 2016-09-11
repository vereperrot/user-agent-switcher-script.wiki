Welcome to the user-agent-switcher-script wiki!:fireworks:


# Custom your user agent
* Just open and edit the *useragentstring.txt* text file.
* *useragentstring.txt* supports the IE, Chrome, Safari, Opera, Firefox newest version browsers.

# Portable Firefox reset the user agent string to default
1. Type the string *about:config* to the location bar.
1. Click I'll careful. I promised! button.
1. Search *agent* then right click on the **general.useragent.override** to show the menu.
1. Select reset menu item to set this preference as default value.

# Modify the chrome browser user agent string
1. Create a chrome shortcut to the desktop.
1. Right click on the shortcut then select properties item.
1. In the target input box append string "C:\Program Files\Google\Chrome\Application\chrome.exe"  **--user-agent="USER_AGNET_STRING"**. Then click ok button to apply it.

# Modify the firefox browser user agent string
1. In the profile directory create a file name as **user.js**.
1. Edit **user.js** file. Add string *user_pref("USER_AGNET_STRING");*
1. The user agent string will change after you restart the firefox browser.

# Create a incognito window shortcut for Chrome browser 
1. Create a chrome shortcut to the desktop.
1. Right click on the shortcut then select properties item.
1. In the target input box append string "C:\Program Files\Google\Chrome\Application\chrome.exe"  **-incognito**. Then click ok button to apply it.