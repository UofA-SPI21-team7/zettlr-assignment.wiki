> Proposed tray design to add as a comment to [issue #175](https://github.com/Zettlr/Zettlr/issues/175)

Hi, this is [UofA-SPI21-team7](https://github.com/UofA-SPI21-team7) proposed tray design. The design is consistent with [comment 703186459](https://github.com/Zettlr/Zettlr/issues/175#issuecomment-703186459).

_Note:_ Our team's project has a fixed schedule. If our team has time, we can propose additional goals with advanced features such as new note, search, user configurable menus, etc.

1. Add `Leave app running in the notification area` (Windows/Linux) and `Show app in the notification area` (MacOS) to **Preferences** ➔ **Advanced**.

   1. Defaults to false (for all operating systems).
   1. Windows and Linux preferences:

      ![Preferences](https://raw.githubusercontent.com/UofA-SPI21-team7/zettlr-assignment/0f63ef3fd7f274f6dd6a6ff5c0fdb80b18c44a97/images/Zettlr%23175-design-preferences-Windows-10-Linux.png)

   1. MacOS preferences:

      ![Preferences](https://raw.githubusercontent.com/UofA-SPI21-team7/zettlr-assignment/0f63ef3fd7f274f6dd6a6ff5c0fdb80b18c44a97/images/Zettlr%23175-design-preferences-MacOS.png)


1. When `Leave app running in the notification area` (Windows/Linux) / `Show app in the notification area` (MacOS) is false, Zettlr design is unchanged.

1. When `Leave app running in the notification area` (Windows/Linux) / `Show app in the notification area` (MacOS) is true:

   1. If Zettlr is running AND the `Leave app running in the notification area` (Windows/Linux) / `Show app in the notification area` (MacOS) is true, the tray icon will be visible (regardless if Zettlr window(s) are visible or not). This is consistent with [Slack app](https://slack.com) and many more apps.

   1. Selecting **File** ➔ **Quit** will quit. This design is unchanged.

   1. Windows 10:

      1. Clicking 🗙 in the window's titlebar will close the window. Zettlr will not quit.

      1. Left click the tray icon will show and bring-to-the-front the Zettlr window in the last displayed location in the last displayed size.

         ![Design taskbar](https://raw.githubusercontent.com/UofA-SPI21-team7/zettlr-assignment/main/images/Zettlr%23175-design-taskbar.png)

      1. Right click the tray icon ➔ **Quit** will quit Zettlr. Same function as File ➔ Quit. If there are unsaved changes, show and bring-to-the-front the Zettlr window and display the 'There are unsaved changes' modal dialog.

         ![Design Windows 10](https://raw.githubusercontent.com/UofA-SPI21-team7/zettlr-assignment/main/images/Zettlr%23175-design-taskbar-with-quit-Windows-10.png)

   1. MacOS:

      1. Clicking 🗙 in the window's titlebar will close the window. Zettlr design is unchanged.

      1. Left click the tray icon ➔ **Open Zettlr** will show and bring-to-the-front the Zettlr window in the last displayed location in the last displayed size. MacOS doesn't support left/right click the tray icon, function is slightly different to Windows 10.

      1. Left click the tray icon ➔ **Quit** will quit Zettlr. Same function as **File** ➔ **Quit**. If there are unsaved changes, show and bring-to-the-front the Zettlr window and display the 'There are unsaved changes' modal dialog.

         ![Design MacOS](https://raw.githubusercontent.com/UofA-SPI21-team7/zettlr-assignment/main/images/Zettlr%23175-design-taskbar-with-quit-MacOS.png)

   1. Linux - Gnome desktop:

      1. Clicking 🗙 in the window's titlebar will close the window. Zettlr will not quit.

      1. Update `electron-builder` (which creates the .deb- and .rpm-packages) and `electron-forge` (which packages the app before the installation-packages .deb and .rpm are created) so that libappindicator is shipped with Zettlr or installed alongside.

      1. If running Gnome, tray requires gnome-shell extension [AppIndicator Support](https://extensions.gnome.org/extension/615/appindicator-support/) to be installed. It is not appropriate to bundle/auto-install a gnome-shell extension. Instead, detect if [AppIndicator Support](https://extensions.gnome.org/extension/615/appindicator-support/) is installed. Add an additional check during boot [in this function](https://github.com/Zettlr/Zettlr/blob/develop/source/app/util/environment-check.ts) that sets an environment variable that indicates whether or not support is given.

         _Note:_ This step may be difficult to implement.

      1. If [AppIndicator Support](https://extensions.gnome.org/extension/615/appindicator-support/) support is not detected, disable (grey-out) `Leave app running in the notification area` preference and set to false. Provide hover-over help why the preference is not available.

      1. Left click the tray icon ➔ **Open Zettlr** will show and bring-to-the-front the Zettlr window in the last displayed location in the last displayed size. Linux doesn't support left/right click the tray icon, function is slightly different to Windows 10.

      1. Left click the tray icon ➔ **Quit** will quit Zettlr. Same function as **File** ➔ **Quit**. If there are unsaved changes, show and bring-to-the-front the Zettlr window and display the 'There are unsaved changes' modal dialog.

         ![Design Linux Gnome](https://raw.githubusercontent.com/UofA-SPI21-team7/zettlr-assignment/main/images/Zettlr%23175-design-taskbar-with-quit-Fedora-33-Gnome.png)

   1. Linux - KDE desktop:

      1. Clicking 🗙 in the window's titlebar will close the window. Zettlr will not quit.

      1. Left click the tray icon ➔ **Open Zettlr** will show and bring-to-the-front the Zettlr window in the last displayed location in the last displayed size. Linux doesn't support left/right click the tray icon, function is slightly different to Windows 10.

      1. Left click the tray icon ➔ **Quit** will quit Zettlr. Same function as **File** ➔ **Quit**. If there are unsaved changes, show and bring-to-the-front the Zettlr window and display the 'There are unsaved changes' modal dialog.

         ![Design Linux KDE](https://raw.githubusercontent.com/UofA-SPI21-team7/zettlr-assignment/main/images/Zettlr%23175-design-taskbar-with-quit-Fedora-33-KDE.png)


