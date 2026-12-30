Fallout 4 RT Installer (GOG version)

One window that installs theSchizz92's Fallout 4 ray tracing renderer, version 1.3, for the GOG Game of the Year Edition.
It downloads the source code from GitHub, builds it on your own PC and puts it into a separate copy of your game. Your GOG installation isn't changed.
Download the newest version
What you get
Ray-traced sun and lamp shadows, bounced light and sunbeams
New water with waves, and optional ray-traced reflections on metal
NVIDIA DLSS, Ray Reconstruction, frame generation and Reflex
Runs above 60 fps without the game speeding up
All of that is theSchizz92's work. This installer adds:
One Install button. It finds your GOG game and gets the free build tools you're missing.
Ray tracing settings before you play. Switches, sliders and three presets.
Save backups before installing and before you play.
An Update button when newer ray tracing code is on GitHub.
A desktop shortcut, and an Uninstall button that leaves your GOG game and saves alone.
What you need
	
Game	Fallout 4 GOTY from GOG, in English, version 1.10.163, without mods. The Steam version doesn't work.
Windows	Windows 10 (2004 or later) or 11, 64-bit
Graphics card	One with DirectX ray tracing (DXR 1.1). DLSS needs an NVIDIA RTX card, and frame generation an RTX 40 or newer.
Free space	About 65 GB while installing. It ends up around 45 GB, or less after Free up space.
Downloads	About 6 GB, plus Visual Studio Build Tools if you don't have them
Newer game version? In GOG Galaxy, open your game, then Manage installation > Configure. Turn off automatic updates and choose 1.10.163.
How to install
Start your normal GOG game once, reach the main menu and quit.
Download the ZIP and extract all of it to a folder you'll keep, such as `C:\F4RT`. Don't put it inside the game folder.
Open `START.cmd`. If you don't have Python, it offers to install it.
If the window says tools are missing, press Get tools.
Press Install. This took about 25 minutes on a fast PC.
Press Play. During play, F10 opens the ray tracing menu.
Keep the installer folder afterwards. The desktop shortcut and the Update button need it.
Questions
The controls feel a little slow.
Turn off frame generation in the settings and restart the game. It makes the picture smoother but adds some delay.
It stutters at first.
That's shaders being made the first time you see something. They're saved, so it gets better as you play.
My old save says content is missing.
Saves from the newer Steam version can use Creation Club items that 1.10.163 doesn't have. A new game is the safest way to play. Don't save over the old one if you want those items back on Steam.
The download of the old compilers takes forever.
One of them comes from the Internet Archive, which can be slow. If it stops with an error, press Install again. Finished steps are kept.
Something went wrong.
The window says why, and `last-log.txt` in the installer folder has the details. Open an issue with that file and your graphics card. The log contains folder names from your PC, so look through it first.
Tested on
One PC so far: RTX 4090, Core i9-14900K, 3840 x 2160, DLSS Quality. It ran at roughly 90 to 120 fps without frame generation. Other graphics cards, other languages and mods haven't been tested with this installer. Reports are welcome.
Please don't share the built game
The `Fallout4.exe` this makes on your PC contains Bethesda's code. Don't upload it or the installed folder. Share this page instead: the ZIP has only scripts, with no game files, no executables and no NVIDIA files. You need your own copy of Fallout 4. Nothing here removes copy protection.
Credits
The ray tracing, the water and everything you see in the game are the work of these projects. Please give them a star:
Fallout4-RT by theSchizz92 and the f4rhi contributors
f4_decomp and f4_decomp_exe by momusdigital and contributors
NVIDIA DLSS and NvAPI, downloaded under NVIDIA's own licenses
This installer is unofficial. It isn't affiliated with these projects, Bethesda, GOG, NVIDIA or Microsoft.
