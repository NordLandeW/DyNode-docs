# Changelog

This page contains detailed release notes and related instructions for DyNode updates.

## [v0.2.8.3](https://github.com/NordLandeW/DyNode/releases/tag/v0.2.8.3) (2026-12-08)

This release includes several bug fixes and performance improvements.

* Reduced stuttering when saving projects.
* Fixed some visual issues.

## [v0.2.8.2](https://github.com/NordLandeW/DyNode/releases/tag/v0.2.8.2) (2026-11-22)

This release includes bug fixes and improvements to performance and visuals.

* Fixed a crash that could occur when recording video.
  * Previously, if the encoder could not keep up, frames waiting to be encoded could build up until DyNode ran out of memory.
* Improved the Dynamite style.
  * The scoreboard and pause bar no longer obscure notes.
  * Limiting the number of simultaneous hit frames and lights reduces stutter on dense charts.

## [v0.2.8.1](https://github.com/NordLandeW/DyNode/releases/tag/v0.2.8.1) (2026-11-19)

This is a hotfix for v0.2.8.

* Fixed an issue where notes on the left and right lanes were too narrow in the Dynamite style.
* Fixed an issue where notes moved with the `side` command immediately returned to their original lane.
* Adjusted the drawing order of some visual effects.

## [v0.2.8](https://github.com/NordLandeW/DyNode/releases/tag/v0.2.8) (2026-11-19)

This version adds support for a new style and includes bug fixes and performance improvements.

* Use <kbd>Ctrl+F9</kbd> to switch between the Dynamix and Dynamite styles.
* Addressed some rendering issues.
* Improved notifications for asynchronous project saves.
* Fixed an issue where font fallback did not work correctly in chart titles.
* Improved chart readability.
  * Adjusted the drawing order of some visual effects.
  * Reduced the density of some particle effects.
* Improved the reliability of project imports.
* Fixed an issue where a downgrade warning could appear even when the version in the configuration was equivalent to the application version.
* Further improved rendering performance.
* Updated the engine runtime to version 2026.1.

## [v0.2.7.4](https://github.com/NordLandeW/DyNode/releases/tag/v0.2.7.4) (2026-10-01)

This version includes some bug fixes and performance improvements.

* Improved note rendering performance.
* Fixed an issue where exiting the application before a project save finished could interrupt the save.
* Improved resource cleanup and handling during application shutdown.
* Fixed potential window message handling errors during application shutdown.
* Improved the handling of usage statistics and error reports during application shutdown.
* Video frame caches are now released when closing a video or resetting the background.
* Fixed concurrent read and write issues involving notes and Timing Points.
  * Thanks to Keternal for the clues that helped fix this issue.
* Fixed an issue where the `.lin`, `.cos`, `.crom`, and `.cub` curve commands could generate duplicate notes at existing control points in some cases.
* Fixed an issue where chart titles containing line breaks or characters forbidden in Windows filenames could result in invalid default filenames for Save As, export, and similar operations.
* Fixed an issue where icon resources were not released when repeatedly opening input dialogs.
  * Thanks to Keternal for the clues that helped fix this issue.
* Removed simplified mode.
  * The `simplify` setting in existing configurations will be ignored.

## [v0.2.7.3](https://github.com/NordLandeW/DyNode/releases/tag/v0.2.7.3) (2026-09-12)

This version includes some bug fixes.

* Fixed an issue where switching projects during a save could write the new project's content to the previous project's file and incorrectly update the current project path.
* Fixed an issue where a failed save could leave the application stuck in the saving state, preventing further manual saves and autosaves.
* Fixed an issue where repeatedly using Save As to save to different directories could leave music, background, or video files uncopied to the new directory.
* Fixed an issue where moving a Timing Point past other Timing Points could produce incorrect beatlines, snapping, and BPM query results.
* Fixed an issue where entering a BPM below 0 could cause beatline rendering to hang the application.
* Fixed an issue where undo could produce incorrect results after quickly adjusting note widths.
* Fixed an issue where a chart import or export could still be reported as complete after failing.
* Fixed an issue where a video decoding failure during recording could leave synchronous frame retrieval waiting indefinitely, causing the application to freeze.
* Fixed memory leaks caused by beatline rendering resources not being released when switching projects and an extra buffer not being released when importing XML / DY charts.
* Fixed several other issues.

## [v0.2.7.2](https://github.com/NordLandeW/DyNode/releases/tag/v0.2.7.2) (2026-08-05)

This version includes new features, bug fixes, and performance improvements.

* Added `.d` as a new alias for the `.dup` command.
* Fixed an issue where Tap note hitboxes were offset.
* Fixed an issue where side flashing indicators reduced rendering performance.
* Further improved note rendering performance.


## [v0.2.7.1](https://github.com/NordLandeW/DyNode/releases/tag/v0.2.7.1) (2026-06-30)

This version includes some bug fixes.

* Fixed an issue where some project settings, such as the title, might not refresh correctly in the editor after creating a new project.
* Fixed an issue where changes to selected notes might not be reflected immediately in some cases.

## [v0.2.7](https://github.com/NordLandeW/DyNode/releases/tag/v0.2.7) (2026-06-28)

This version includes some bug fixes and new features.

* Fixed an issue where clearing Timing Points did not work correctly in some cases.
* The expression feature received a major feature update.
  * Property variables are now bound to note properties in real time.
  * Added the `bar` / `abar` / `bpm` / `meter` / `tptime` note properties.
  * Added support for read-only and write-only variables.
    * `pi` changed from a function to a read-only variable.
    * `index` is now a read-only property variable.
  * Added the `ttb` / `btt` / `tabd` functions.
  * For more details, see [Advanced Editing/Expressions](guide/advanced-edit.md#expressions).


## [v0.2.6.7](https://github.com/NordLandeW/DyNode/releases/tag/v0.2.6.7) (2026-06-21)

This version includes some bug fixes and a new feature.

* Fixed a compatibility issue affecting some systems.
* Fixed an issue where backing up a non-existent project could cause an error.
* Improved project backup behavior so an incorrect timestamp is less likely to fall back to 1970.
* A warning will now appear when placing a Tap note that may be completely covered by another Tap note.

## [v0.2.6.6](https://github.com/NordLandeW/DyNode/releases/tag/v0.2.6.6) (2026-05-18)

This version includes a bug fix.

* Fixed an issue where, after failing to open a corrupted project file, creating and saving a new project could produce invalid project data.

## [v0.2.6.5](https://github.com/NordLandeW/DyNode/releases/tag/v0.2.6.5) (2026-05-17)

This version includes some bug fixes.

* Improved the project file saving process to reduce the risk of project file corruption caused by application errors, system errors, or interrupted writes during saving.
* A small number of emergency backups will now be kept automatically when saving projects.
* Fixed an issue where a failed save could still be reported as successful and update the current project path to the failed target.
* Fixed an issue where opening some projects containing encoding errors could cause the application to crash or fail to report the error correctly.
* Fixed an issue where undo/redo could report errors in some cases.
* Fixed an issue where undoing/redoing Timing Points could lead to incorrect results.
* Fixed minor stuttering when saving existing projects.


## [v0.2.6.4](https://github.com/NordLandeW/DyNode/releases/tag/v0.2.6.4) (2026-04-09)

This release contains a few bug fixes.

* Updated the engine version.
  * This fixes an issue where the window was placed incorrectly when maximized in some cases.
* Fixed an issue where the application would crash when opening a project in rare cases.
* Fixed an issue where the background animation on the startup screen was inconsistent across different framerates.

## [v0.2.6.3](https://github.com/NordLandeW/DyNode/releases/tag/v0.2.6.3) (2026-03-02)

This release includes a compatibility fix.

* Fixed a Windows 10 compatibility issue that could cause a crash when backing up a project.

## [v0.2.6.2](https://github.com/NordLandeW/DyNode/releases/tag/v0.2.6.2) (2026-03-01)

This release includes bug fixes and other improvements.

- Fixed a silent crash that could occur when opening a project.
- Increased the rendering limit for beat subdivisions from `28` to `128`.
- Fixed an issue where the Input Method Editor (IME) interfered with application input.
- Improved analytics and error reporting features.
- Improved stability when exiting the application.

## [v0.2.6](https://github.com/NordLandeW/DyNode/releases/tag/v0.2.6) (2026-02-25)

This version includes new features, bug fixes, and other improvements.

- Expressions now have basic support for functions.
  - Added a series of built-in functions.
- Improved audio synchronization and fixed some latency issues.
  - There will no longer be uncertain slight delays when playing back charts.
  - The device music playback delay may have changed compared to the previous version depending on the file. The delay settings may need to be readjusted accordingly.
- Improved the effect, latency, and fixed related issues of the "Disable Pitch Shift" feature.
  - Removed the experimental flag for the "Disable Pitch Shift" feature.
- Added read support for older versions of the XML chart format.
- The default encoder for video recording is now changed to H.264 to improve compatibility.
- Added an available interval parameter for curve generation commands.
- Further improved the rendering efficiency of the preview mode.
- Fixed an issue where the window size failed to reset when exiting full screen.
- Fixed an issue where importing dyn / xml files failed under some versions.
- Updated the about page and the credits list.

## [v0.2.5.1](https://github.com/NordLandeW/DyNode/releases/tag/v0.2.5.1) (2026-02-05)

This version contains several bug fixes.

* Added an option to completely disable particle effects.
* Fixed an issue where undoing large-scale operations in preview mode would cause lag.
* Fixed an issue where note width was unexpectedly snapped when copying and pasting notes.
* Updated GameMaker Runtime to the latest version.

## [v0.2.5](https://github.com/NordLandeW/DyNode/releases/tag/v0.2.5) (2026-01-11)

This version includes new features and bug fixes.

* Added quick duplicate and deduplicate commands. See [Advanced Features/Duplicate and Deduplicate Commands](guide/advanced-edit.md#duplicate-and-deduplicate-commands) for details.
* Fixed an issue where the current project's memory was not correctly released when opening another project.
* Fixed several issues in localization files.

## [v0.2.4.2](https://github.com/NordLandeW/DyNode/releases/tag/v0.2.4.2) (2025-12-25)

This version includes some bug fixes.

* Fixed an issue where corrupted configuration files would cause the game to crash at startup.
* The `.snap` command will now apply to all notes if no notes are selected.
* Updated localization files.
* Updated Gamemaker Runtime to the latest version.

## [v0.2.4.1](https://github.com/NordLandeW/DyNode/releases/tag/v0.2.4.1) (2025-12-16)

This release fixes a minor issue.

* Fixed a crash caused by allowing sampling operations on simultaneous notes.

## [v0.2.4](https://github.com/NordLandeW/DyNode/releases/tag/v0.2.4) (2025-12-15)

This version includes new features and bug fixes.

* Added command functionality. See [Advanced Editing/Commands](guide/advanced-edit.md#commands) for details.
  * Added basic property editing commands.
  * Added curve-filling commands.
    * Added four types of curves: Linear / Cosine / Natural Cubic Spline / Centripetal Catmull-Rom Spline.
  * Added batch snapping command.
  * Added batch centering command.
  * Added a command to fix out-of-bounds notes.
  * Added some other advanced commands.
* Fixed an issue where the video decoding feature could not utilize hardware acceleration.
* Fixed a flickering issue when playing video from the beginning.
* Fixed an issue where the color transition on the start screen failed in some cases.
* Video playback speed will now be consistent with the music speed.
* The background video is now rendered correctly when recording video.

## [v0.2.3](https://github.com/NordLandeW/DyNode/releases/tag/v0.2.3) (2025-12-06)

This version includes new features, bug fixes, and performance improvements.

* You can now drag and drop files into the window to open projects or import music/background files.
* A warning will now appear if you adjust beat lines without setting a Timing Point first.
* Improved program startup speed and added a pre-loading screen.
* Refactored the video decoding function.
  * Videos can now be rendered on the screen at their native resolution.
* The default language will now follow the system settings during initial setup.
* Mitigated stuttering issues caused by frame time fluctuations.
  * Updated Gamemaker Runtime version to 2024.14.
* Improved some other animation performances.

## [v0.2.2.1](https://github.com/NordLandeW/DyNode/releases/tag/v0.2.2.1) (2025-11-30)

This version includes bug fixes and performance improvements.

* Fixed a crash caused by pressing <kbd>Delete + Backspace</kbd>.
* Improved the background drawing efficiency of the start screen.
* Improved the back-end efficiency of the editing interface.

## [v0.2.2](https://github.com/NordLandeW/DyNode/releases/tag/v0.2.2) (2025-10-21)

This version includes new features and bug fixes.

* Added the ability to record charts to video.
  * Use <kbd>TAB</kbd> to open the toolbar to access this feature.
  * See [Chart Editing/Others/Record Chart to Video](guide/edit.md#record-chart-to-video) for details.
* Added the `side` property to advanced expressions.
  * See [Advanced Editing/Expressions](guide/advanced-edit.md) for details.
* Fixed some other UI issues.

## [v0.2.1](https://github.com/NordLandeW/DyNode/releases/tag/v0.2.1) (2025-10-06)

This version includes several bug fixes and feature adjustments.

* Fixed an issue where the length of a dragged Hold note was calculated incorrectly in some cases.
* Adjusted the area size for switching the falling side with the right mouse button.
  * Increased the detection area for dual-sided editing.
* Added hotkey support for the numeric keypad (numpad).
* Added multilingual support for advanced expressions.
* Fixed a font rendering error at the bottom during automatic updates.
* Refactored and improved multilingual support for automatic updates.
* Removed some old code and made other improvements.

## [v0.2.0.5](https://github.com/NordLandeW/DyNode/releases/tag/v0.2.0.5) (2025-09-21)

This version contains several bug fixes.

* Fixed a rare crash that could occur after undoing a rapid batch adjustment of note widths.
* Fixed an issue where chart paths containing Japanese/Korean characters could not be saved correctly.
* Fixed an issue where projects could not be created correctly if the program path contained Japanese/Korean characters.

## [v0.2.0.4](https://github.com/NordLandeW/DyNode/releases/tag/v0.2.0.4) (2025-08-27)

This version contains some important bug fixes and compatibility improvements.

* Fixed a crash issue when DyNode starts on some CPU models.
  * Removed AVX instruction set optimization to be compatible with unsupported CPU models.
* Fixed an issue where the video was played in advance during the blank time of the beatmap playback.
* Fixed a calculation error for the Timing Points and note offsets of exported Dynamaker-modified format charts.
  * Both Timing Points and note offsets were incorrectly added with an offset determined by the first Timing Point.
* Restricted the creation of Timing Points. It is now not possible to create two different Timing Points at the same time.
  * This restriction has not yet been added to imported Timing Points.

## [v0.2.0.3](https://github.com/NordLandeW/DyNode/releases/tag/v0.2.0.3) (2025-08-18)

This version is a hotfix patch that includes some performance optimizations and stability improvements.

* Fixed a stuttering issue when saving projects.
* Further reduced the opacity of visual effects and adjusted to a more natural blending mode.
* Attempted to mitigate an issue where DyNode could not start / initialize properly in some environments.
* Attempted to mitigate stuttering issues caused by excessive visual effects in some cases.
  * A hard limit has now been added to the visual effects cap.

For the complete changelog, please see the v0.2.0 release.

## [v0.2.0.2](https://github.com/NordLandeW/DyNode/releases/tag/v0.2.0.2) (2025-08-16)

This version is a hotfix patch that includes some major bug fixes and stability improvements.

* DyNode now requests the system to use the high-performance GPU by default on multi-GPU setups, rather than the integrated graphics.
* Refactored some modules to mitigate issues with unresponsive or non-appearing text input/file read/save dialogs.
  * Removed an external library dependency.
* Fixed an issue where Timing Points could still be copied when multiple notes were selected.
* Fixed a crash that could occur when placing notes while the project statistics were open.
* Fixed an issue where project statistics were not updated correctly after placing notes.
* Fixed an issue where the chart content became corrupted after using Timing Correction.

For the complete changelog, please see the v0.2.0 release.

## [v0.2.0.1](https://github.com/NordLandeW/DyNode/releases/tag/v0.2.0.1) (2025-08-14)

This version contains a hotfix patch for the previous version.

* Fixed a rendering error that occurred after globally adjusting note times.
    * This issue was caused by Sub not correctly synchronizing Hold data.
* Fixed a rendering error that could be caused by some undo operations.
    * This issue was caused by Sub not correctly synchronizing Hold data.
* Fixed an issue where changing only the `time` variable in an expression still changed the Hold length.
* Fixed an issue where multiple asynchronous project save events could be triggered simultaneously.

For the complete changelog, please see the v0.2.0 release.

## [v0.2.0](https://github.com/NordLandeW/DyNode/releases/tag/v0.2.0) (2025-08-13)

This version introduces major architectural changes, code refactoring, and optimizations for performance and rendering in DyNode.

### Performance Optimizations

* Significantly improved the efficiency of chart importing, exporting, playback, and editing.
* Refactored the rendering module for playback mode (mode 5), now capable of efficiently rendering a large number of objects.
* Extensive code refactoring and other optimizations.
* Removed some obsolete code.

### Feature Changes

* Added the ability to quickly import .xml / .dy charts via "Open Project". See [Open Project](guide/project.html#open-project) for details.
* The project file format has been updated to `dyn file format v1`. See [File Formats](guide/file-formats.html) for details.
* After performing global operations on a chart, the editor no longer forces a switch back to editing mode (mode 4).
* The default mode for creating a new chart is now playback mode (mode 5).
* A 1-second blank period has been added when replaying a chart using <kbd>Enter</kbd>.
* The <kbd>Ctrl+F5</kbd> shortcut for exporting charts has been deprecated.
* The <kbd>Ctrl+L/K</kbd> function for note time jumping has been removed.

### Bug Fixes

* Fixed incorrect calculation of music latency. DyNode now correctly handles latency for all music formats.
    * In previous versions, this latency was introduced by FMOD's DSP Buffer, which DyNode failed to account for.
    * After updating, the global music offset and `FMOD_MP3_DELAY` settings will be reset to `0`.
        * The meaning of these settings has not changed.
        * You may need to reconfigure the offset if necessary.
* Improved handling of particle effect limits.
* Fixed issues with incorrect handling of relative file paths in some cases.

### Visual Improvements

* The screen is now rendered at the correct resolution.
    * No longer locked to `1920x1080`. The resolution now changes dynamically with the window size.
    * Related configuration options have been removed.
* Slightly adjusted the transparency and blending modes of visual effects.

## [v0.1.18.1](https://github.com/NordLandeW/DyNode/releases/tag/v0.1.18.1) (2025-07-17)

This version includes several bug fixes.

* Fixed an issue where too many Hold particles could be added at once.
* Fixed an issue where background files could not be loaded if the file extension contained uppercase letters.
* Fixed an issue where the expression function could not handle positive and negative signs correctly.

## [v0.1.18](https://github.com/NordLandeW/DyNode/releases/tag/v0.1.18) (2025-06-16)

This version includes major visual updates and performance improvements.

* Retuned particle effects.
* Adjusted and added several existing and previously missing visual effects.
* Updated visual styles for the `Sakura` and `Piano` themes.
  * These optional themes may affect note readability to some extent.
* Improved program performance.
  * Added limits to the number of special effects and particles.
  * DyNode’s current engine and architecture struggle with rendering large numbers of objects on screen; performance issues become severe with over 5,000 objects.
* Holding <kbd>Alt</kbd> and left-clicking now allows quick adjustment of the playback progress bar.
* Fixed various other UX issues.
* Updated the download source for automatic updates.
  * GitHub Releases is now the primary source.


## [v0.1.17.4](https://github.com/NordLandeW/DyNode/releases/tag/v0.1.17.4) (2025-05-07)

This version includes several bug fixes.

* Fixed an issue where background videos failed to play properly.
  * Rolled back Gamemaker Runtime to 2024.8.
* Fixed a crash caused by unknown difficulty symbols in XML files.
* Fixed a crash issue when saving projects due to randomness.
* Fixed several crashes caused by encoding issues.
* Temporarily removed the background blur effect.

## [v0.1.17.2](https://github.com/NordLandeW/DyNode/releases/tag/v0.1.17.2) (2025-03-07)

This version includes important stability improvements and bug fixes.

- Significantly improved the reliability of project saving.  
- Fixed an occasional issue where saving a project resulted in an empty file, causing project progress loss.  
  - This issue was caused by an external library, occurring randomly with an unknown cause.

## [v0.1.17.1](https://github.com/NordLandeW/DyNode/releases/tag/v0.1.17.1) (2025-02-27)

This version includes several bug fixes.

* Fixed multiple issues where double-tap snapping note input was incorrectly cleared.  
* Updated the compression library (Zstandard) to version 1.5.7.  
* Replaced several links.

## [v0.1.17](https://github.com/NordLandeW/DyNode/releases/tag/v0.1.17) (2025-02-22)

This release includes feature adjustments and bug fixes.

- You can now invert the selection for individual notes.
- Added a setting to configure the project’s compression level.
- The toggle for enabling or disabling particle effects has been moved to the global settings.
- Fixed an issue where particle effects would be out of sync at different frame rates.
- Improved error handling and stability when saving projects.
- Fixed a formatting issue in the English language interface.
- Fixed an issue where file corruption during updates would halt the update process.
- Refactored the XML chart import process to enhance efficiency.

## [v0.1.16.10](https://github.com/NordLandeW/DyNode/releases/tag/v0.1.16.10) (2024-12-29)

This version includes several bug fixes and feature adjustments.

* The up arrow key now only toggles between dual-sided and front.
* Fixed an issue where quick duplication ignored the tail timing of Hold notes.
* Fixed an error that occurred when reopening a project after auto‐saving in snap/copy mode.
  * If the project is currently in snap mode, the current auto‐save will now be skipped.
* Fixed a potential memory leak issue.

## [v0.1.16.9](https://github.com/NordLandeW/DyNode/releases/tag/v0.1.16.9) (2024-12-13)

This version includes several feature adjustments, bug fixes, and localization updates.

* **Localization updates:**
  * Updated the translation texts for English and Traditional Chinese.
  * Added Japanese language.
* Removed some incorrect bar-number snap information for notes in certain cases.
* Adjusted the visual display when snapping notes.
* You can now use Alt + mouse wheel to quickly adjust the snap‐center note when snapping.
* Adjusted the movement logic of the Mixer.
* Made the disappearance of Hold note tails visually consistent with the original.

## [v0.1.16.8](https://github.com/NordLandeW/DyNode/releases/tag/v0.1.16.8) (2024-11-25)

This version includes several bug fixes.

* Fixed an issue where, in some cases, moving the mouse to the top edge of the screen in fullscreen mode failed to adjust the time.
* Fixed an issue where auto‐update did not work properly when the path contained Chinese characters.
* Fixed an issue where auto‐saving occurred even when no chart was loaded.
* Removed forced refresh rate synchronization under VSync.

## [v0.1.16.7](https://github.com/NordLandeW/DyNode/releases/tag/v0.1.16.7) (2024-11-10)

This version includes several bug fixes.

* Fixed abnormal behavior when adjusting note lengths while placing notes.
* Fixed an issue where, under certain circumstances, music might be played repeatedly after the end.

## [v0.1.16.5](https://github.com/NordLandeW/DyNode/releases/tag/v0.1.16.5) (2024-10-29)

This version includes some bug fixes and feature adjustments.

* Added the ability to delete all notes using the <kbd>Backspace + Delete</kbd> key combination.
* Fixed an error when importing .dy files.
* Removed the transitional animation for KPS.

## [v0.1.16.4](https://github.com/NordLandeW/DyNode/releases/tag/v0.1.16.4) (2024-10-12)

This version includes several bug fixes.

* Fixed an issue where, during quick duplication, notes could not snap to off‐screen beat lines.
* Fixed an issue where input state was not properly cleared in some cases.

## [v0.1.16.3](https://github.com/NordLandeW/DyNode/releases/tag/v0.1.16.3) (2024-09-18)

This version includes several bug fixes.

* Fixed an issue where .dyn files could not be imported correctly.
* Fixed a crash caused by chart information not being completely cleared during import.

## [v0.1.16.2](https://github.com/NordLandeW/DyNode/releases/tag/v0.1.16.2) (2024-08-30)

This version includes several bug fixes.

* Fixed an occasional crash at startup.
* Fixed an issue where frequent IO clearing caused function key inputs to be lost.

## [v0.1.16.1](https://github.com/NordLandeW/DyNode/releases/tag/v0.1.16.1) (2024-08-09)

This version includes one bug fix.

* Fixed an issue where creating a Timing Point after selecting a note caused a crash.
  * This could lead to the game crashing.
  * It might be mistakenly regarded as modifying a Timing Point.

## [v0.1.16](https://github.com/NordLandeW/DyNode/releases/tag/v0.1.16) (2024-08-03)

This version includes performance optimizations and bug fixes.

* Greatly improved smoothness when saving larger projects.
* Improved overall editing efficiency for larger projects.
* Projects from older versions will now be automatically backed up when loaded in a new version.
* Improved several input‐related issues.
  * The editor will no longer read function keys like Ctrl or Alt when the window is not in focus.
* The shortcut for showing all notes has been moved to the right Alt key.
* Auto‐save reminders will not be shown during playback mode.
* Removed some unnecessary information from project files.
* Improved the advanced expression feature.
* Added data collection functionality.
  * See [Getting Started](guide/getting-started.md) for details.

## [v0.1.15](https://github.com/NordLandeW/DyNode/releases/tag/v0.1.15) (2024-07-25)

This version includes new features and several bug fixes.

* Fixed an issue where auto‐update did not work properly when the installation path contained spaces.
* Reduced the size of project files.
  * Because .dyn files now use a new saving method, earlier versions cannot read .dyn files saved in this version.
* Auto‐save now backs up projects.
* You can now use <kbd>Ctrl+D</kbd> to quickly duplicate notes to the next beat.
* Fixed some outdated error messages.
* Fixed an issue where reminder intervals were sometimes too long.
* When VSync is enabled, the maximum FPS is now locked to the screen refresh rate.
* Several other improvements.

## [v0.1.14](https://github.com/NordLandeW/DyNode/releases/tag/v0.1.14) (2024-07-22)

This version includes new features, bug fixes, and performance improvements.

### New Features

* Added new functions to the statistics page:
  * Project duration
  * KPS statistics
  * Current BPM display
* Added a "Save As" function.
  * Use <kbd>Ctrl+Shift+S</kbd> to save a project under a new name.
* Added auto‐update functionality.
  * You can now directly receive updates within DyNode.
* Optimized the descriptions for undo/redo actions.
  * Action descriptions are now more specific.
* The "Select All" function now only applies to notes visible on the screen.
* The export function to Dynamaker format has been moved to <kbd>F6</kbd>.
* Added two new configuration options:
  * `autoSaveTime` to adjust the auto‐save interval. The new default is 180 seconds.
  * `VIDEO_UPDATE_FREQUENCY` to adjust the video playback refresh rate. The new default is 60Hz.

### Bug Fixes

* Temporarily alleviated a serious memory leak issue caused by some global undo operations.

### Performance Optimizations / Miscellaneous

* Optimized performance when saving projects.
* Removed configuration reloading functionality.

## [v0.1.13.4](https://github.com/NordLandeW/DyNode/releases/tag/v0.1.13.4) (2024-05-12)

This version includes a few minor bug fixes.

* Fixed an issue where, under rare circumstances, precision loss could cause notes on the left and right at the same time to be misaligned.
* Fixed an issue where the error correction function might ignore notes at the end of a chart.
* Added the `offsetCorrection` configuration for the error correction function, allowing you to adjust the correction range.
* Updated the Gamemaker Runtime version to 2024.4.

## [v0.1.13.3](https://github.com/NordLandeW/DyNode/releases/tag/v0.1.13.3) (2024-04-12)

This version includes several bug fixes.

* Fixed an issue in dual‐sided editing mode where pasted notes might not be synchronized on the falling side.
* Improved the warning for notes going off‐screen.
  * Now notes are only warned if they are completely invisible.
  * Fixed an issue where the off‐screen warning was repeatedly triggered.
* Fixed a potential crash caused by cutting/snap notes.
* The default setting for MP3 file music delay (FMOD_MP3_DELAY) has now been changed to 0.
  * This change only affects new installations of DyNode.
* Fixed several potential issues related to video playback.
* Updated the Gamemaker Runtime version to 2024.2.

## [v0.1.13.2](https://github.com/NordLandeW/DyNode/releases/tag/v0.1.13.2) (2024-02-21)

This version includes some minor bug fixes and optimizations.

* Optimized the threshold handling for dragging to adjust note widths. Now, the width change calculation only begins after the threshold is triggered.
* You can now modify the threshold for note width adjustment in the configuration file.
* Fixed an issue where importing older Dynamaker chart files could cause a crash.
* Starting from this version, auto‐update prompts for each version will only appear once.

## [v0.1.13.1](https://github.com/NordLandeW/DyNode/releases/tag/v0.1.13.1) (2024-01-28)

This version includes one bug fix.

* Fixed an issue where dragging the tail of a Hold note caused the game to crash.

## [v0.1.13](https://github.com/NordLandeW/DyNode/releases/tag/v0.1.13) (2024-01-23)

This version includes new features and bug fixes.

### New Features

* Added functions for modifying and correcting Timing. See [Timing/Modify Timing Point](guide/timing.html#modify-timing-point) and [Timing/Timing Correction](guide/timing.html#timing-correction) for details.
* Now supports multi‐selecting notes on different sides and batch operations on them. See [Chart Editing/Multi-select Across Sides](guide/edit.html#multi-select-across-sides) for details.
* Now supports simultaneous editing of notes on both left and right sides. See [Chart Editing/Dual-sided Editing](guide/edit.html#dual-sided-editing) for details.
* Toggling between bar number and time display now shows accurate bar numbers. See [Timing/Time and Bar Number](guide/timing.html#time-and-bar-number) for details.
* In the visually consistent default width mode, pasted/snapped notes will automatically adjust their width.
* Added support for importing the .dy chart format.
* Now, settings for particle effects are saved within the project.
* Holding <kbd>Shift</kbd> now accelerates adjustments made with <kbd>A/D</kbd>.
* Adjusting note width during paste will no longer reset the note's width.
  * You can still manually reset it using <kbd>Ctrl+V</kbd>.
* You can now hold the <kbd>Alt</kbd> key to display information for all notes.
* A threshold for triggering width adjustment when placing notes has been added.
  * This helps avoid accidental width adjustments when placing notes.

### Localization

* Supplemented/improved the English translations.

### Bug Fixes and Improvements

* Fixed an issue where low frame rates caused incorrect IO clearing.
* Added warnings and fixed related crashes when importing early Dynamaker chart files.
* Corrected and improved several transition animations.
  * Avoided unnecessary transitions.
  * Fixed some unnatural flickering.
* Fixed some multilingual issues.
* Several other improvements.

### Feature Removals

* Removed the option to manually modify Bar settings.
  * Removed global Bar/Offset settings.
  * Removed warning messages after overriding Bar settings.

### Documentation

* Documentation will now be cached locally, so it can be accessed offline.
* You can now perform online searches within the documentation from the upper right corner.
* Multiple entries have been updated and corrected.

## [v0.1.12.5](https://github.com/NordLandeW/DyNode/releases/tag/v0.1.12.5) (2024-01-03)

This version includes some bug fixes.

* Fixed an issue where the Chain note texture was missing pixels.
* The transition animations will now behave consistently across different frame rates.
  * (Excluding particle animations.)
* Fixed a potential issue where videos could not play properly.
* Updated the Gamemaker Runtime to v2023.11.1.160.
  * This update brings some bug fixes and efficiency improvements.

## [v0.1.12.4](https://github.com/NordLandeW/DyNode/releases/tag/v0.1.12.4) (2023-11-24)

This version includes some bug fixes and feature changes.

### Bug Fixes

* Fixed an issue where the English left bracket `[` could not be displayed correctly in titles.
* Fixed an issue where the game would fail to start if DyCore.dll could not be loaded on older systems.
* Fixed an issue where pressing `Ctrl+C` in copy mode caused a crash.
* Fixed potential crash issues related to video playback.
* Fixed an issue where IO was not cleared properly when the window lost focus due to a high time threshold.
* Removed the libfilesystem extension to attempt to fix some related issues.

### Feature Changes

* When creating a new project, the default beat line opacities are now 50%, 0%, 0% (front, left, right).
* The beat line opacity settings for a project are now saved.
* Optimized the Mixer's handling of multi‐taps.
* The export function for Dynamaker‐modified has been moved to the shortcut <kbd>Ctrl+F5</kbd>.
* When multi‐selecting notes, a highlighted center point for dragging will appear.
* Fixed an issue with the priority selection of the drag center point when multi‐selecting notes.
* Now, the position highlight for notes on both sides will be displayed simultaneously.

## [v0.1.12.3](https://github.com/NordLandeW/DyNode/releases/tag/v0.1.12.3) (2023-09-05)

This version includes some bug fixes and new features.

### Bug Fixes

* Attempted to fix an issue where deleting notes could cause the game to crash.
* Fixed an issue where the music volume was reset after the music finished playing.
* Fixed an issue where the background lighting sometimes remained static.

### Visual Improvements

* Redesigned the layout of the score board and made related visual adjustments to more closely resemble the original Dynamix.
* Optimized the text display in the TAB toolbar.

### New Features

* Notes at the same timestamp will now be highlighted with a block.
* You can now double‐click a snapped note.
  * The double‐clicked note becomes the snap center.
    ![Double Click Snap](./guide/double_click.gif)
* The error correction function now replaces the millisecond rounding function.
  * By default, consecutive notes within a 2ms error will be aligned to the earliest note in that group.
* Added an experimental option to disable pitch change in the TAB toolbar.
  :::warning
  The current experimental disable‐pitch option will significantly increase audio delay and may have many underlying issues.
  :::
* Project‐related files will now be copied to the project’s directory when saving, and by default files are read using relative paths.
  * These related files include music, background, and video files.
  :::warning
  The project file format in this version will break compatibility with older versions. Please back up your project files as needed before updating.
  :::

### Miscellaneous

* Updated the Gamemaker Runtime version to 2023.6.

## [v0.1.12.2](https://github.com/NordLandeW/DyNode/releases/tag/v0.1.12.2) (2023-07-05)

This version includes some bug fixes.

* Removed an external library, thereby fixing several issues it caused, such as:
  * OBS not being able to capture DyNode’s screen via game recording.
  * The game slowing down when clicking on the game screen while a dialog is open.
  * DyNode in the foreground being recognized by Windows as a background application.
  * Some unexplained stuttering issues.
* Fixed an issue where a "NOTE DELETE ERROR" crash caused the game to terminate.
* Updated the Gamemaker Runtime to 2023.6.

## [v0.1.12.1](https://github.com/NordLandeW/DyNode/releases/tag/v0.1.12.1) (2023-06-17)

This version fixes a major issue from v0.1.12 which could cause exported charts to be unreadable.

* Fixed an issue with the XML parser that could cause exported charts to occasionally be unreadable.
  * The issue was due to an incorrect order of the version and encoding attributes in the XML Declaration on the first line of the XML file. The correct format should be `<?xml version="1.0" encoding="UTF-8"?>`, but DyNode’s XML parser might output it as `<?xml encoding="UTF-8" version="1.0"?>`.
  * This issue may have occurred since v0.1.11.5.
  * Removed the encoding attribute from the XML Declaration.
* Slightly increased the brightness of Hold notes.

## [v0.1.12](https://github.com/NordLandeW/DyNode/releases/tag/v0.1.12) (2023-06-11)

The main changes in DyNode v0.1.12 compared to v0.1.11 are as follows.

### New Features

* Added three new beat line styles. See [Chart Editing/Beat Line Styles](guide/edit.html#beat-line-styles) for details.
* The color of the note center blocks is now closer to that of the original Dynamaker.
* Added a function to adjust delay. See [Chart Editing/Delay Adjustment](guide/edit.html#delay-adjustment) for details.
* Added a top toolbar and functions to adjust music volume and background brightness. See [Chart Editing/Toolbar](guide/edit.html#toolbar) for details.
* Added the ability to set custom beat subdivisions. See [Chart Editing/Custom Beat Subdivision](guide/edit.html#custom-beat-subdivision) for details.
* Added an experimental feature: expressions. See [Advanced Features/Expressions](guide/advanced-edit.html#expressions) for details.
* Added English and Traditional Chinese languages.
  * Thanks to @Jmakxd for providing the translations.
* When undoing/redoing, the editor view will automatically move to the time where the action occurred.
* Added an upper limit for undo operations (3000).

### Bug Fixes

* Fixed an issue where off‐screen warnings were not triggered correctly during undo/redo.
* Fixed an issue where video background opacity was not calculated correctly.
* Fixed an issue where the particle system was not reset when reloading configuration.
* Fixed an issue where setting a global Bar did not take effect.
* Fixed a potential crash caused by undo operations.
* Fixed an issue where scrolling speed varied at different refresh rates.
* Fixed an issue where importing/exporting XML crashed when one of the sides had no notes.
* Fixed an issue where deleting Hold notes did not delete the SUB note.
* Fixed an issue where Hold notes did not display as expected in certain cases.
* Fixed an issue where background gradient animations remained static before the song started.
* Fixed incorrect note count statistics.
* Fixed an issue where beat lines did not display correctly under negative bars.

### Visual Improvements

* Hold note boundaries will no longer overlap.
  * The note drawing process has been refactored.
* Increased the opacity of the title.
* Reduced the brightness of Hold note backgrounds.

### Performance Improvements

* Beat lines will no longer be drawn when not needed.
* Other performance improvements.

### Miscellaneous

* Added an "About" page.
* The flow speed setting will now be saved with the project.
* You can use <kbd>Ctrl+F6</kbd> to randomize the chart (0.1.11.1.4.1).
* Added a limit on note width (must be > 0.01).
* Updated the Gamemaker Runtime to 2023.4.
