
This guide is specifically for Windower4 users. A similar process will apply to anyone running Ashita, but I don't have that and am unable to confirm the specific steps.

## 1. Get the XIPivot addon
I highly recommend you use the XIPivot addon. This addon allows you to use dat files without overwriting the ones in your FFXI installation folder.

By default, XIPivot requires that you install dat file mods under _Windower4/addons/XIPivot/data/DATs_, but I have an [updated version](https://github.com/Kaiconure/XIPivot/releases) that lets you specify a root folder anywhere on your system. This might be handy if you don't want to store dozens of gigabytes of files on the same drive that Windower is running out of.

You can load XIPivot manually by typing `//lua load xipivot` into the FFXI chat window. DAT files are loaded upon zoning, so you won't see anything change immediately.

To auto-load XIPivot when you launch FFXI, add the following somewhere near the bottom of your *Windower4/scripts/init.txt* file:
```
lua load xipivot
```

## 2. Get some texture packs
Download the texture packs you want. I recommend [AshenbubsHD-Basic](https://www.nexusmods.com/finalfantasy11/mods/1?tab=files) and [NextHD](https://www.nexusmods.com/finalfantasy11/mods/12?tab=files) (*not* the lore-friendly pack if you want map annotations).

Once you have your packs, install them to your XIPivot root folder. Again, by default this will be _Windower4/addons/XIPivot/data/DATs_, but you can change that using my updated version.

Installation typically involves extracting a ZIP or RAR file directly into your XIPivot root folder. If you grabbed the packs I suggested above, you should have ROM folders under the following paths:

- _Windower4/addons/XIPivot/data/DATs/AshenbubsHD-Basic_
- _Windower4/addons/XIPivot/data/DATs/NextHD_

These will become our "overlay paths" in the next step.

## 3. Configure XIPivot to load your packs
XIPivot works by allowing you to configure a series of "overlay paths". These are folders that are searched, in order, when FFXI tries to load a DAT file. The search stops when any given file is found. Your base FFXI install is always the last place searched, which means any file _not_ modded will just fallback to the default.

You configure your overlays by editing _Windower4/addons/XIPivot/data/settings.xml_. XML files are just specially formatted text files, so open up _settings.xml_ with your favorite text editor. Visual Studio Code, Notepad++, or Notepad are great options.

Once opened, find the line that looks like this:

```
        <overlays />
```

This should usually be on or near line #8. You will replace that line with the folder names of the packs you want to load, in order, separated by commas. If you followed my advice above, the new line would look like the following:

```
        <overlays>AshenbubsHD-Basic,NextHD</overlays>
```

_Note: If you do *not* have a settings.xml file, it just means you haven't loaded XIPivot yet. This file is generated automatically on load if it does not exist, so this is the easiest way to get it. Just run `//lua load XIPivot` in the chat window._

Once done, save the file and feel free to close your editor.

At this point, you will need to reload XIPivot. This is necessary anytime you've made changes to the configuration and/or your mod files. To do so, just type the following into the FFXI chat window:

```
//lua reload XIPivot
```

You will _always_ need to zone in order to see dat file updates, so do that now.

## 4. Wrapping it up
At this point, you should be happily loading your new texture packs or mods. NextHD is what gives you annotated maps, so you should see that in both the in-game map and the FFXIDB map overlay.

Enjoy!

<img width="792" height="392" alt="image" src="https://github.com/user-attachments/assets/89c12277-de81-4cc1-b6b3-4d2401fa65bf" />

<img width="1056" height="514" alt="image" src="https://github.com/user-attachments/assets/86009d57-8bd2-4a79-afd0-f7c110964a6b" />



