This page is for admins/moderators to learn some critical game moderation work. 

## Adding/removing mods

1. Log into the [RDP](https://support.microsoft.com/en-us/windows/how-to-use-remote-desktop-5fe128d5-8fb1-7a23-3b8a-41e636865e8c). Please ask other admins for the user name/password if you don't have one.
2. Find the Torch app window.
3. Stop the app by pressing the "Stop" button (\*1) (\*2).
4. Open the config file at `$TORCH/Instance/Saves/$SESSION/Sandbox_config.sbc`. (\*3)
5. Edit `<Mods>` array in XML. 
6. Optional: Commit the change to Git. (\*4)
7. Press "Start" button on the Torch app window. The app will reboot.
8. Confirm that your changes are applied in the "Mods" tab on the Torch app window.

- \*1 -- In HNZ setup, "Close" button would auto-restart the app. This would make it difficult for you to apply changes in files, because game would overwrite them upon saving, then immediately load them upon starting.
- \*2 -- The "Mods" tab in Torch app window would only work after opening the app before starting the instance. In HNZ setup, this tab is irrelevant because Torch apps are configured to auto-restart and skip past that time frame in 5 second or less. 
- \*3 -- HNZ desktop usually has [VSCode](https://code.visualstudio.com/) window open, which you can leverage to find relevant folders/files with ease.
- \*4 -- Only add relevant lines in the `<Mods>` array. In HNZ setup, you can use [Fork client](https://git-fork.com/) to do the work on GUI.