[SIZE="5"][COLOR="SeaGreen"]APH Profiler[/COLOR][/SIZE]
[COLOR="Gray"][i]Measures which add-on is spending your frame time, parsed a slice at a time so the reading itself never stutters.[/i][/COLOR]

[SIZE="3"][COLOR="DarkOrchid"]Dependencies:[/COLOR][/SIZE]

This addon requires:
[LIST]
[*] [url="https://www.esoui.com/downloads/info4917-LibAPH.html"][COLOR="#FF69B4"]LibAPH[/COLOR][/url] [COLOR="Gray"][i](Required Unified helpers shared with my addons)[/i][/COLOR]
[/LIST]

Optionals for additional features:
[LIST]
[*] [url="https://www.esoui.com/downloads/info7-LibAddonMenu-2.0.html"][COLOR="#FF69B4"]LibAddonMenu-2.0[/COLOR][/url] [COLOR="Gray"][i](Required for the PC Settings Menu)[/i][/COLOR]
[*] [url="https://www.esoui.com/downloads/info584-LibHarvensAddonSettings.html"][COLOR="#FF69B4"]LibHarvensAddonSettings[/COLOR][/url] [COLOR="Gray"][i](Required for the Console Settings Menu)[/i][/COLOR]
[*] [url="https://www.esoui.com/downloads/info2275-LibDebugLogger.html"][COLOR="#FF69B4"]LibDebugLogger[/COLOR][/url] [COLOR="Gray"][i](Optional logging)[/i][/COLOR]
[/LIST]

[b]Without the optional Dependencies:[/b] You can still run the addon entirely independent, and control its settings via built-in slash commands as a standalone utility.

[SIZE="3"][COLOR="DarkOrchid"]Slash Commands[/COLOR][/SIZE]

[LIST]
[*] [color=#00FFFF]/aphp[/color]: starts recording.
[*] [color=#00FFFF]/aphpstop[/color]: stops recording and reads the result.
[*] [color=#00FFFF]/aphpreport[/color]: opens the results window with the last report.
[*] [color=#00FFFF]/aphpwindow[/color]: shows or hides the results window.
[*] [color=#00FFFF]/aphpexport[/color]: opens the last report as text you can copy [COLOR="Gray"][i](PC)[/i][/COLOR].
[/LIST]

[COLOR="Gray"][i]After a /reloadui the results window opens on [b]This run (none yet)[/b]. Earlier scans are still saved: pick one under [b]Showing[/b], or under [b]Compare against[/b]. With [b]Don't save scans[/b] on, a scan lasts only until the reload. On PC, [b]Start/Stop Scan[/b] in Controls starts or stops a scan; it has no key until you set one.[/i][/COLOR]

[center]
[b][COLOR="Orange"]⚠️ CONSOLE TESTING NOTES ⚠️[/COLOR][/b]
This addon was developed and tested on [b][COLOR="#FF69B4"]PC / Steam Deck[/COLOR][/b] [COLOR="Gray"][i](using Force Console Flow for console testing)[/i][/COLOR].

[SIZE="5"][COLOR="Red"]LICENSE & USAGE[/COLOR][/SIZE]

Copyright © 2026 [COLOR="#FF69B4"]@APHONlC[/COLOR]. All rights reserved. See LICENSE.md

[COLOR="Gray"][i](For permissions or inquiries, contact [COLOR="#FF69B4"]@APHONlC[/COLOR] on ESOUI.)[/i][/COLOR]

[SIZE="5"][COLOR="Red"]Credits[/COLOR][/SIZE]
[b][COLOR="Orange"]I would like to thank the following:[/COLOR][/b]
[COLOR="Gray"][i](For providing resources and their awesome projects)[/i][/COLOR]
[url="https://wiki.esoui.com/Main_Page"][color=#fa9c1b]ESOUI Wiki[/color][/url]
[url="https://forums.elderscrollsonline.com/en/discussion/694799/console-addon-memory"][color=#fa9c1b]ESO Forums[/color][/url]
[url="https://github.com/esoui/esoui"][color=#fa9c1b]@sirinsidiator[/color][/url]
[url="https://www.esoui.com/downloads/info4074-ESOluaAPIintellisenseforVisualStudioCode.html"][color=#fa9c1b]@Flat-Badger-1971[/color][/url]
[url="https://www.esoui.com/downloads/info7.html"][color=#fa9c1b]@sirinsidiator & @Seerah[/color][/url][COLOR="Gray"][i](LibAddonMenu-2.0)[/i][/COLOR]
[url="https://www.esoui.com/downloads/info584.html"][color=#fa9c1b]@Harven & @votan[/color][/url][COLOR="Gray"][i](LibHarvensAddonSettings)[/i][/COLOR]
[url="https://www.esoui.com/downloads/info2275.html"][color=#fa9c1b]@sirinsidiator[/color][/url][COLOR="Gray"][i](LibDebugLogger)[/i][/COLOR]
[url="https://www.esoui.com/downloads/info1624.html"][color=#fa9c1b]@SinusPi, @merlight, @Rhyono, @Dolgubon[/color][/url][COLOR="Gray"][i](Zgoo High Isle)[/i][/COLOR]
[url="https://www.esoui.com/downloads/info2601.html"][color=#fa9c1b]@Baertram[/color][/url][COLOR="Gray"][i](Mer Torchbug - Fixed and Improved "Variable inspector/Scripts/Events/and more")[/i][/COLOR]

[b][COLOR="Orange"]Inspired the idea of APH Profiler:[/COLOR][/b]
I wanted a lightweight profiler for console, and a way to compare two data points and view their timeline without exporting anything.
[url="https://www.esoui.com/downloads/info2166-ESOProfiler.html"][color=#fa9c1b]ESO Profiler[/color][/url][COLOR="Gray"][i](@votan, @sirinsidiator)[/i][/COLOR]

[b][COLOR="Orange"]Things my addon is compatible with:[/COLOR][/b]
[url="https://www.esoui.com/downloads/info2275.html"][color=#fa9c1b]LibDebugLogger[/color][/url][COLOR="Gray"][i](read its log outside the game with the [url="https://sir.insidi.at/or/logviewer/"]log viewer[/url])[/i][/COLOR]

[b][COLOR="Orange"]Testers & Suggestions:[/COLOR][/b]
[color="#FF69B4"]@Drakius192[/color]

[b][color=#9CD04C]Check out my other addons/projects:[/color][/b]

[url="https://www.esoui.com/downloads/fileinfo.php?id=4388#info"][color=#fa9c1b]Auto Lua Memory Cleaner[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4116#info"][color=#fa9c1b]Permanent Memento[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=3249#info"][color=#fa9c1b]Tamriel Trade Center, HarvestMap, ESO-Hub, ESOUI Auto-Updater[/color][/url] [COLOR="Gray"][i](Linux, macOS, SteamDeck, & Windows)[/i][/COLOR]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4965#info"][color=#fa9c1b]APH Search[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4964#info"][color=#fa9c1b]APH-On Manager[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4963#info"][color=#fa9c1b]APH Profiler[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4962#info"][color=#fa9c1b]APH FPS Graph[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4961#info"][color=#fa9c1b]APH CodeRunner[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4922#info"][color=#fa9c1b]Character Bound Item Hider[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4923#info"][color=#fa9c1b]One APH a Time[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4960#info"][color=#fa9c1b]ALC Benchmark[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4917#info"][color=#fa9c1b]LibAPH[/color][/url]

[b][color=#ff3300][SIZE="4"]BUG REPORTS[/SIZE][/color][/b]
If you encounter any issues, please submit a report [url="https://www.esoui.com/portal.php?id=360&a=listbugs"]here[/url]
For feature requests, please submit them [url="https://www.esoui.com/portal.php?id=360&a=listfeatures"]here[/url]
[/center]