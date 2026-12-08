Beware: This is only a rough patch for newer versions. It only works for studio. You may need to apply manual patches to make it start (see issues).

# Permissions

Directories Resolve has to write to (license activation, LUTs, logs, extras, ...) belong to the `davinci` group. Add your user to it and log in again:

    sudo gpasswd -a "$USER" davinci

# Known issues and fixes

Always have a look at the [Arch Wiki](https://wiki.archlinux.org/title/DaVinci_Resolve).
