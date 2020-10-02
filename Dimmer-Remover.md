This customization removes the annoying gray panel that goes across the entire screen except for a small portion at the bottom. The only thing needed for this customization is adding `exec statichud_removedimmer` to your `autoexec.cfg`. 

If you do not have an autoexec, navigate to your `tf/custom/` folder and create a new folder named `mystuff`, then within that make another folder called `cfg`. Finally, create a text document called `autoexec.cfg` and add the line from the previous paragraph to it.

Please note, this WILL NOT work with mastercomfig unless you specifically have the antialias version. This is due to mastercomfig blocking the `mat_antialias` command, which is the only reliable way to remove the dimmer.