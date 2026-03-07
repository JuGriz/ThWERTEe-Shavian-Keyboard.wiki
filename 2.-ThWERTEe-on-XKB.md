#### XKB Layout Map
![ThWERTEe Desktop Layout Map](https://github.com/JuGriz/ThWERTEe-Shavian-Keyboard/blob/main/images/ThWERTEe_desktop.png)

## Installing on XKB 

> [!CAUTION]
You will need root/admin permissions on your Linux machine to modify the configuration files. <br/> 
These instructions have worked for me, but I can't guarantee they will work for you, and in the worst case they could make your keyboard unusable. **Proceed with caution.**

1. **Locate where XKB stores its config files on your machine:** <br/>
For my Fedora 42 machine, it's `/usr/share/X11/xkb/`, but the file structure differs between certain distributions so you _will_ have to do some legwork on your own here. <br/>
This directory will be referred to as `[xkb]` for the installation steps.

2. **Put the layout file in the layout folder:** <br/>
Copy the file [shavian](https://github.com/JuGriz/ThWERTEe-Shavian-Keyboard/blob/main/shavian) to `[xkb]/symbols/`. 

3. **Make a backup of your original `evdev.xml` file:** <br/>
Copy `[xkb]/rules/evdev.xml` to another folder as a backup (e.g.; Desktop, Documents, etc.). This step is crucial: if you perform these steps incorrectly then your keyboard can easily become unusable, and making it usable again will be _much_ more difficult without a backup.

4. **Insert the addendum code into `evdev.xml`:** <br/>
Open `[xkb]/rules/evdev.xml`, find the line that says `</layoutList>` (make sure the slash is there), and insert the contents of [add_to_evdev.xml](https://github.com/JuGriz/ThWERTEe-Shavian-Keyboard/blob/main/add_to_evdev.xml) directly before that line. 

4. **Restart your computer:** <br/>
Reboot so the changes are put into effect. (This step may not be necessary depending on your machine and distribution.)

5. **Activate your layout:** <br/>
Open your System Settings and go to <ins>Keyboard</ins> > <ins>🞣 Add...</ins>. Type in `Shavian` in the search, select your new layout, and click <ins>OK</ins>. <br/>
At the bottom, add a shortcut to switch between layouts (e.g.; `meta`+`space`). Click <ins>Apply</ins> when you're all done.

**You should now be able to type in Shavian in the ThWERTEe layout on your Linux!**

> [!IMPORTANT]
Sometimes an update will overwrite `[xkb]/rules/evdev.xml`, so if the layouts stop working after updating then you may need to repeat steps 3-5, possibly 6 as well.

***

### XKB Performance Issues 

#### Keyboard Shortcuts
- In certain situations, keyboard shortcuts won't work while using a Shavian XKB keyboard layout. The reasons for this are varied; certain applications, text fields, shortcuts, and permutations of those factors all contribute.
- This problem doesn't exist for just ThWERTEe, nor for just Shavian layouts. From my research and limited technical knowledge, non-latinic keyboard layouts seem to generally have these problems. 
   * If anyone wants to troubleshoot this issue, I'll happily update this with the solution. 