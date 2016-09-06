# Downloads and Setup

## Required Downloads and Items
* A copy of Fire Emblem Fates (either digital or physical)
* A 3DS with access to the [Homebrew Launcher](https://smealum.github.io/3ds/) and the [Homebrew Starter Kit](https://smealum.github.io/3ds/) (under the Preparing your SD card section) or a 3DS with custom firmware (CFW) and a CIA installer
* The latest release of [FEFTwiddler](https://github.com/Soaprman/FEFTwiddler/releases)
* The latest release of [JKSM](https://github.com/J-D-K/JKSM/releases) (.cia for CFW users or .3dsx for Homebrew users)
* A Windows PC or a Mac that can emulate Windows
* The updated [Characters and Class ID List .xlsx](https://doc-10-68-docs.googleusercontent.com/docs/securesc/akplvttuodimlc8oqpeeoira0r4hn6se/c57smd886tjf0nanppk40rar6l4lble4/1471507200000/10467081241262916494/15139202391943871828/0B1G4kJdCJB5cbGRJM09oc3VOdkk?e=download) (open with Microsoft Excel) provided by [Omegablu](https://gbatemp.net/members/omegablu.385598/) on GBAtemp
* System requirements: .NET Framework 4.5.2 or higher

## Optional Downloads
These files are NOT required in order to hex edit a character. I just thought I would include them so that people can use them in their games. All of these are attached to the posts. You can use FEFTwiddler's Import Unit button to import these units after downloading and extracting the zip files. <br>
* [Izana and Yukimura](https://gbatemp.net/threads/feftwiddler-fire-emblem-fates-save-editor.422439/page-81#post-6491155) for the Revelation route  provided by [KunoichiZ](https://gbatemp.net/members/kunoichiz.299089/) (myself) on GBAtemp
* [All of the Bosses](https://gbatemp.net/threads/feftwiddler-fire-emblem-fates-save-editor.422439/page-92#post-6547603) that can be captured provided by Omegablu<br>
* The [amiibo characters](https://gbatemp.net/threads/feftwiddler-fire-emblem-fates-save-editor.422439/page-81#post-6495428) (Marth, Ike, Robin, Lucina) provided by KunoichiZ<br>
* The [characters](https://mega.nz/#!hspxjTyQ!yJ4Za2LdKb2rCCyorwP-02W4Xr2ozQvlsM2gpqM_V9A) from [Omegablu's Custom Playable Bosses Custom DLC](https://gbatemp.net/threads/release-fe-fates-playable-bosses-dlc-collection.428600/) collection
* The [characters](https://mega.nz/#!05AXXKpB!lYEwxfqNTjMIcznxhHNIeNE0R_qbDgLDFzNWdeIEEcE) from [DeathChaos25's Custom Playable Characters Custom DLC](https://gbatemp.net/threads/fe-fates-usa-custom-playable-characters-dlc.422272/) set

## Getting Your Save File
1. Download the starter kit linked above and move the 3ds folder and the boot.3dsx from the starter folder to the root of your SD card.<br>
1. Download the latest release of JKSM and extract the zip file.<br>
1. For CFW users, go to the CFW Users section. For Homebrew users, go to the Homebrew Users section.<br>

### CFW Users
1. Move the JKSM.cia and the JKSV folder to the root of your SD card.<br>
1. Put your SD card back into your 3DS, go to the CIA installer of the choice, and install the JKSM.cia.<br>
1. Open JKSM and let it do what it needs to do to set up.<br>
1. If you have a digital copy of Fates, select to the SD/CIA option. If you have a physical copy of Fates, insert the cartridge into your system and select the Cartridge option. <br>
1. Use the Up and Down keys on the D-Pad to select your game and press A. <br>
1. Select Save Data Options, Export Save, New, and type in a name. JKSM will now extract the save. <br>
1. Turn off your system, take out your SD card, and insert it into your computer. <br>

### Homebrew Users
1. Move the 3ds folder to the root of your SD card and let it merge with the 3ds folder you added in step 1.<br>
1. Go to the Homebrew Launcher through the entrypoint of your choice. Go ahead and insert your cartridge of Fates, find the JK’s Save Manager application, Press A and then click on Fire Emblem Fates. <br>
1. Click on Save Data Options > Export Save > New > Enter a name for the save then press the A button to confirm the name. Press A after it has completed. <br>
1. Go back to the menu of JKSM by pressing B (where you see the option to export Save Data or Extra Data), go down to Exit and Press A. You will then be brought back to the Homebrew Menu. Press Start then A to reboot and go back to the Home Menu.<br>
1. Turn off your system, take out your SD card, and insert it into your computer. <br>

## Opening Your Save File in FEFTwiddler
Opening up your save file in FEFTwiddler is really simple. FEFTwiddler automatically decompresses the save files so that you don't need to use FEAST to decompress it.<br>
<br>
1) Download the latest release of FEFTwiddler which was linked above and extract the zip file. <br>
2) Double-click the .exe file to open it. Go to File > Open File.<br>
3) Go to your SD card’s root and find the JKSV folder. Go to Saves > Fire_Emblem_Fates, and open the folder with the name of the save you created earlier. Chapter0 is the top save file, Chapter1 is the middle save file, and Chapter2 is the bottom save file.<br>
4) In FEFTwiddler, click on the Unit Viewer tab and click on the character you want to hex edit in the section to the left of the window. <br>
5) On the bottom right hand corner of the window is an Open Hex Editor button (underneath Export Unit and Delete Unit).
Click it to open up the built-in hex editor window.