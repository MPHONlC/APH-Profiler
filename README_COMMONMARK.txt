# APH Profiler

*Measures which add-on is spending your frame time, parsed a slice at a time so the reading itself never stutters.*

## Dependencies

Requires **LibAPH** (shared helper library, hard dependency).

Optionals for additional features:
- **LibAddonMenu-2.0:** required for the PC Settings Menu.
- **LibHarvensAddonSettings:** required for the Console Settings Menu.
- **LibDebugLogger:** optional logging.

Without the optional dependencies, the addon still runs entirely independently and can be controlled via built-in slash commands as a standalone utility.

## Slash Commands

- `/aphp`: starts recording.
- `/aphpstop`: stops recording and reads the result.
- `/aphpreport`: opens the results window with the last report.
- `/aphpwindow`: shows or hides the results window.
- `/aphpexport`: opens the last report as text you can copy (PC).

**Note:** After a `/reloadui` the results window opens on **This run (none yet)**. Earlier scans are still saved: pick one under **Showing**, or under **Compare against**. With **Don't save scans** on, a scan lasts only until the reload. On PC, **Start/Stop Scan** in Controls starts or stops a scan; it has no key until you set one.

**Console Testing Notes:** This addon was developed and tested on **PC / Steam Deck** (using Force Console Flow for console testing).

## License

Copyright © 2026 @APHONlC. All rights reserved. See LICENSE.md

This add-on is not created by, affiliated with, or sponsored by ZeniMax Media Inc. or its affiliates. The Elder Scrolls® and related logos are registered trademarks or trademarks of ZeniMax Media Inc. in the United States and/or other countries. All rights reserved.

For permissions or inquiries, contact @APHONlC on ESOUI.

## Credits

I would like to thank the following, for providing resources and their awesome projects:

- ESOUI Wiki
- ESO Forums
- @sirinsidiator
- @Flat-Badger-1971
- @sirinsidiator & @Seerah (LibAddonMenu-2.0)
- @Harven & @votan (LibHarvensAddonSettings)
- @sirinsidiator (LibDebugLogger)
- @SinusPi, @merlight, @Rhyono, @Dolgubon (Zgoo High Isle)
- @Baertram (Mer Torchbug - Fixed and Improved "Variable inspector/Scripts/Events/and more")

Inspired the idea of APH Profiler:
- I wanted a lightweight profiler for console, and a way to compare two data points and view their timeline without exporting anything.
- ESO Profiler (@votan, @sirinsidiator)

Things my addon is compatible with:
- LibDebugLogger (read its log outside the game with the log viewer)

Testers & Suggestions:
- @Drakius192

Check out my other addons/projects:
- Auto Lua Memory Cleaner
- Permanent Memento
- Tamriel Trade Center, HarvestMap, ESO-Hub, ESOUI Auto-Updater (Linux, macOS, SteamDeck, & Windows)
- APH Search
- APH-On Manager
- APH Profiler
- APH FPS Graph
- APH CodeRunner
- Character Bound Item Hider
- One APH a Time
- ALC Benchmark
- LibAPH

## Bug Reports

If you encounter any issues, please submit a report on ESOUI

For feature requests, please submit them on ESOUI
