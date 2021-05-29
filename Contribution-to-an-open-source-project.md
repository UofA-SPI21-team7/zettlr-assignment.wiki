> From [assignment](https://myuni.adelaide.edu.au/courses/64871/assignments/215155):

# Date: 31-May-2021 12pm

> From [team presentation schedule, corrected times](https://myuni.adelaide.edu.au/courses/64871/discussion_topics/546784).


## What did you contribute? (1 point) (30s) (Zihe Peter)

A tray in the system notification area for Zettlr.  
* Issue [#175](https://github.com/Zettlr/Zettlr/issues/175).
* Implementation pull request [#2026](https://github.com/Zettlr/Zettlr/pull/2026)
* Documentation pull request [#103](https://github.com/Zettlr/zettlr-docs/pull/103)

**Implementation**: 19 files changed, 395 insertions(+), 19 deletions(-)

| Added  | Deleted | Filename |
| ------ | ------- | :-------- |
|1       |0       |CHANGELOG.md|
|2       |0       |electron-builder.yml|
|82      |0       |forge.config.js|
|-       |-       |resources/icons/png/22x22_white.png|
|4       |0       |source/app/lifecycle.ts|
|1       |0       |source/app/service-providers/assets/get-config-template.ts|
|1       |0       |source/app/service-providers/assets/types.config-provider.d.ts|
|4       |0       |source/app/service-providers/assets/types.tray-provider.d.ts|
|144     |0       |source/app/service-providers/tray-provider.ts|
|56      |0       |source/app/util/environment-check.ts|
|2       |0       |source/common/vue/form/Form.vue|
|40      |11      |source/common/vue/form/elements/Checkbox.vue|
|2       |0       |source/global.d.ts|
|6       |4       |source/main.ts|
|22      |3       |source/main/modules/window-manager/index.ts|
|7       |0       |source/main/zettlr.ts|
|11      |0       |source/win-preferences/preferences.vue|
|7       |0       |source/win-preferences/schema/advanced.js|
|3       |1       |webpack.main.config.js|

**Documentation**: 8 files changed, 34 insertions(+)
| Added  | Deleted | Filename |
| ------ | ------- | :-------- |
|1       |0       |config/en.yml|
|-       |-       |docs/en/img/zettlr-icon-16x16.png|
|-       |-       |docs/en/img/zettlr-taskbar-Windows-10.png|
|-       |-       |docs/en/img/zettlr-taskbar-change-save-warning-Windows-10.png|
|-       |-       |docs/en/img/zettlr-taskbar-extension-support-warning.png|
|-       |-       |docs/en/img/zettlr-taskbar-with-quit-Windows-10.png|
|8       |0       |docs/en/reference/settings.md|
|25      |0       |docs/en/reference/tray.md|


![Tray Windows 10](https://raw.githubusercontent.com/UofA-SPI21-team7/zettlr-assignment/main/images/Zettlr%23175-design-taskbar-with-quit-Windows-10.png)
![Tray MacOS](https://raw.githubusercontent.com/UofA-SPI21-team7/zettlr-assignment/main/images/Zettlr%23175-design-taskbar-with-quit-MacOS.png)
![Tray Linux Gnome](https://raw.githubusercontent.com/UofA-SPI21-team7/zettlr-assignment/main/images/Zettlr%23175-design-taskbar-with-quit-Fedora-33-Gnome.png)

Plus a preference for the tray:

![Advanced Preferences](https://raw.githubusercontent.com/UofA-SPI21-team7/zettlr-assignment/0f63ef3fd7f274f6dd6a6ff5c0fdb80b18c44a97/images/Zettlr%23175-design-preferences-Windows-10-Linux.png)

## What was the outcome of your attempted contribution? (1 point) (30s) (Zihe Peter Wang)

1. Positive review of design from Zettlr developers. Issue [#175](https://github.com/Zettlr/Zettlr/issues/175)
1. Positive review of implementation from Zettlr developers. Pull request [#1959](https://github.com/Zettlr/Zettlr/pull/1959)
1. Awaiting merge of updated implementation from Zettlr developers. Pull request [#2026](https://github.com/Zettlr/Zettlr/pull/2026)
1. Awaiting merge of documentation from Zettlr developers. Pull request [#103](https://github.com/Zettlr/zettlr-docs/pull/103)

## What steps did you actually have to follow to contribute? (5 points) (2.5mins) (Craig)

1. Fork Zettlr/Zettlr to [UofA-SPI21-team7](https://github.com/UofA-SPI21-team7)
1. Create issues (sub-issues of [issue 175](https://github.com/Zettlr/Zettlr/issues/175)) and team members self-assign
1. Use "[the GitHub flow](https://guides.github.com/introduction/flow/)". Team members review code.

   ![distribute-the-work](https://raw.githubusercontent.com/UofA-SPI21-team7/zettlr-assignment/main/images/distribute-the-work.png)

1. Follow [Get involved](https://docs.zettlr.com/en/get-involved/)
1. Follow [CONTRIBUTING](https://github.com/Zettlr/Zettlr/blob/develop/CONTRIBUTING.md)
1. Follow [PULL_REQUEST_TEMPLATE.md](https://raw.githubusercontent.com/Zettlr/Zettlr/develop/.github/PULL_REQUEST_TEMPLATE.md)
   - [ ] I documented all behaviour as far as I could do.
   - [ ] I target the develop-branch, and *not* the master branch.
   - [ ] I have tested this extensively and paid extra attention to
        potential cross-platform issues (e.g. Cmd/Ctrl/Super-key bindings)
   - [ ] I have made use of ESLint using the provided configuration from the
        repository's .eslintrc.json file, and it did not complain.
   - [ ] I have added an entry to the CHANGELOG.md.
   - [ ] I matched my code-style to the repository (as far as possible).
   - [ ] I do agree that my code will be published under the GNU GPL v3 license.
   - [ ] As far as JS-files are concerned, I made sure to copy (in case of new files)
        or adapt (in case of existing files) the info in the header.
   - [ ] I synced the latest commits to develop shortly before proposing
        so that no merge issues occur.


## What challenges did you have to overcome? (5 points) (2.5mins) (Zihe Peter)

1. Zettlr didn't build. Raised 3 bugs and a pull request:
   1. [#1850](https://github.com/Zettlr/Zettlr/issues/1850)
   1. [#1851](https://github.com/Zettlr/Zettlr/issues/1851)
      1. PR [#1852](https://github.com/Zettlr/Zettlr/pull/1852) Merged by Zettlr developer [nathanlesage](https://github.com/nathanlesage).
   1. [#2029](https://github.com/Zettlr/Zettlr/issues/2029)
1. Debugging was challenging.
   1. Debugging the main process worked ok. Unable to debug the renderer process. Unable to debug the [Vue.js](https://vuejs.org/).
   1. Zettlr supports hot-loading, but was unreliable.
   1. Debugging breakpoints often didn't work on first attempt. Works on the second attempt.
   1. Zettlr in developer mode takes a long time to start. About 1 minute on a MacBook Air and 2 minutes on windows 10.
   1. It is hard to identify a bug is raised by our development or it is an existing bug in main branch.
1. Testing is challenging as the Tray feature is applied on multiple platforms. It takes times to get different OS and test on them.
1. [Developer documentation](https://docs.zettlr.com/en/get-involved/) is out-of-date. Documented developer commands do not exist: `build:quick` `handlebars` `release:this` `release:win` `watch` `wp:dev` 


## What was your experience interacting with the Open Source community? (4 points) (2mins) (Tianqing)

1. Quick and friendly [welcome message](https://github.com/Zettlr/Zettlr/issues/175#issuecomment-809194834) in response to our team's [introduction message](https://github.com/Zettlr/Zettlr/issues/175#issuecomment-809078533).
1. Responded positively to our team's design [1st](https://github.com/Zettlr/Zettlr/issues/175#issuecomment-814766777). Provided suggested improvements, tips on the Zettlr's code layout, and checklists of things to do (translation, documentation)
1. Helpful forums. Provided assistance to two questions from our team on the forums.
   1. [How to add translatable strings](https://forum.zettlr.com/discussion/417/how-to-add-translatable-strings-to-zettlr-during-development)
   1. [Help documentation screenshots](https://forum.zettlr.com/discussion/424/updating-zettlr-documentation-screenshots-images-theme)
1. Community members have their own schedule and review feedback can take time. Our first PR [#1959](https://github.com/Zettlr/Zettlr/pull/1959) received quick initial feedback, but the full review took 11 days.
1. Contribution process can be easily held up by the open source community. For example, the core Zettlr developer was fairly inactive in late-May because he is studying for an exam on 1st June.

## What did you learn from the feedback you received on your pull request(s)? (4 points) (2mins) (Tianqing)

1. It was a good idea to share a design with Zettlr developers before sharing the implementation. Design received very quick review. Our team exchanged design and ideas back-and-forth with Zettlr developers six times in 16 days. Implementation review is much slower - one exchange in 11 days (Due project owner is a student and has an exam on 1st June).
1. Our initial pull request didn't put the code in the right place according to the Zettlr layout and Zettlr developers. Our team could have engaged to the Zettlr developers earlier about the right place.
1. Zettlr developer review provided high quality comments on our team's code. Review comment themes:
   1. Better architecture (location of where changes should go)
   1. Clearer code
   1. More code comments
1. Require to add proper comment in code for functionality description
1. Zettlr contributions require lint before pull requests. lint helps the Zettlr's reviewer efficiency
1. Be patient. Allow reviewers plenty of time. Open source developer's schedule different to our team's schedule.