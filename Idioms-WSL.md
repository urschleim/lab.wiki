Windows Subsystem for Linux

# Developing with VScode inside WSL

https://code.visualstudio.com/docs/remote/wsl

https://boxofcables.dev/accelerated-kvm-guests-on-wsl-2/

# Basic commands

* `wsl --list --verbose`
* `wsl --terminate Ubuntu...`

../run/resolvconf/resolv.conf

# UI

Start WSL by looking up 'Ubuntu' in the search panel.

* In WSL: `export DISPLAY=:0`
* In Cywin bash: start xwin server: `startxwin -- -listen tcp`
* In Cywin bash: start xwin server: `export DISPLAY=:0`
* In Cywin bash: start xwin server: `xhost +`
* In WSL: `xeyes` should now work.


Windows WSL-root for Explorer access: `\\wsl$`

# Change version

https://www.windowspro.de/tipp/linux-installationen-wsl1-nach-wsl2-konvertieren
* `wsl --set-default-version 2`

Fehler: "... Festplatte komprimiert ..." https://github.com/microsoft/WSL/issues/4103

Okay, after some lucky guesses I've confirmed it and I have an addendum to the workaround (cc @caffme in case this works for you as well) - go to the Ubuntu directory in your profile folder (something like %USERPROFILE%\AppData\Local\Packages\CanonicalGroupLimited...), right click on "LocalState", Properties, Advanced, deselect "Compress contents" (and I suppose "Encrypt contents" as well if that's checked). When it asks whether you want to apply to just this folder or to all subfolders and files, you can say "just this folder", because all you're doing is clearing that "compress" flag. After that the wsl --set-version command should work.

# Yocto specials on WSL2

https://docs.yoctoproject.org/dev-manual/start.html#setting-up-to-use-windows-subsystem-for-linux-wslv2
