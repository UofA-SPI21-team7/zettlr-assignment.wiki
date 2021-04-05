> Proposed tray design to add as a comment to [issue #175](https://github.com/Zettlr/Zettlr/issues/175)

Hi, this is [UofA-SPI21-team7](https://github.com/UofA-SPI21-team7) proposed tray design. The design is consistent with [comment 703186459](https://github.com/Zettlr/Zettlr/issues/175#issuecomment-703186459).

_Note:_ Our team's project has a fixed schedule. If our team has time, we can propose additional goals with advanced features such as new note, search, user configurable menus, etc.

1. Add `Leave app running in notification area when the window is closed` to **Preferences** ➔ **Advanced**.

   1. Defaults to true on Windows.
   1. Defaults to false on MacOS because the MacOS dock provides convenient quick access.
   1. Defaults to false on Linux because Gnome/KDE/etc provides convenient quick access.

   ![Design preference](https://raw.githubusercontent.com/UofA-SPI21-team7/zettlr-assignment/main/images/Zettlr%23175-design-preferences.png)

1. When `Leave app running in notification area when the window is closed` is false, Zettlr design is unchanged.

1. When `Leave app running in notification area when the window is closed` is true:

   1. Zettlr tray icon is visible in notification area when Zettlr is running. Tray icon is visible when Zettlr window is visible too. This is consistent with [Slack app](https://slack.com) and many more apps.

   1. Selecting **File** ➔ **Quit** will quit. This design is unchanged.

   1. Clicking 🗙 in top-right of Zettlr window title bar will hide Zettlr. Zettlr will not quit.

   1. Windows 10:

      1. Left click the tray icon will show and bring-to-the-front the Zettlr window in the last displayed location in the last displayed size.

         ![Design taskbar](https://raw.githubusercontent.com/UofA-SPI21-team7/zettlr-assignment/main/images/Zettlr%23175-design-taskbar.png)

      1. Right click the tray icon ➔ **Quit** will quit Zettlr. Same function as File ➔ Quit. Any changes will be autosaved. I don't think Zettlr has any blocking features (e.g. "Are you sure?" popups) that would block a quit action.

         ![Design Windows 10](https://raw.githubusercontent.com/UofA-SPI21-team7/zettlr-assignment/main/images/Zettlr%23175-design-taskbar-with-quit-Windows-10.png)

   1. MacOS:

      1. Left click the tray icon ➔ **Open Zettlr** will show and bring-to-the-front the Zettlr window in the last displayed location in the last displayed size. MacOS doesn't support left/right click the tray icon, function is slightly different to Windows 10.

      1. Left click the tray icon ➔ **Quit** will quit Zettlr. Same function as **File** ➔ **Quit** (changes autosaved).

         ![Design MacOS](https://raw.githubusercontent.com/UofA-SPI21-team7/zettlr-assignment/main/images/Zettlr%23175-design-taskbar-with-quit-MacOS.png)

   1. Linux - Gnome desktop:

      1. Requires system library libappindicator to be installed (not installed by default on Fedora 33 but available in Fedora default repositories).
      1. Requires gnome-shell extension [AppIndicator Support](https://extensions.gnome.org/extension/615/appindicator-support/) to be installed.
      1. Detect if the libappindicator and [AppIndicator Support](https://extensions.gnome.org/extension/615/appindicator-support/) are installed. If support not detected, disable (grey-out) `Leave app running in notification area when the window is closed` preference and set to false. Provide hover-over help why the preference is not available.

         _Note:_ This step may be difficult to implement.

      1. Left click the tray icon ➔ **Open Zettlr** will show and bring-to-the-front the Zettlr window in the last displayed location in the last displayed size. Linux doesn't support left/right click the tray icon, function is slightly different to Windows 10.

      1. Left click the tray icon ➔ **Quit** will quit Zettlr. Same function as **File** ➔ **Quit** (changes autosaved).

         ![Design Linux Gnome](https://raw.githubusercontent.com/UofA-SPI21-team7/zettlr-assignment/main/images/Zettlr%23175-design-taskbar-with-quit-Fedora-33-Gnome.png)

   1. Linux - KDE desktop:

      1. Left click the tray icon ➔ **Open Zettlr** will show and bring-to-the-front the Zettlr window in the last displayed location in the last displayed size. Linux doesn't support left/right click the tray icon, function is slightly different to Windows 10.

      1. Left click the tray icon ➔ **Quit** will quit Zettlr. Same function as File ➔ Quit (changes autosaved).

         ![Design Linux KDE](https://raw.githubusercontent.com/UofA-SPI21-team7/zettlr-assignment/main/images/Zettlr%23175-design-taskbar-with-quit-Fedora-33-KDE.png)


