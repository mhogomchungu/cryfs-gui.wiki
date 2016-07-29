1.0 How do i change the default mount point prefix?
===================================================
By default,cryfs-gui uses a mount point prefix of "~/.cryfs-gui.tmp".

You can change it to something else by creating a file at "~/.cryfs-gui/mountPrefix"
and add the path you want to be used as mount point prefix in the file on the first line.


2.0 How do i set custom mount point path for my volume?
=======================================================

Unique custom mount point path can be used through adding a volume to the favorite list and then
setting custom mount point path in the "mount point path" field.The volume should then be accessed
through the favorites list.

Favorites list is access through Menu->Favorites.


3.0 How do i start the application minimized?
=======================================================

Start the application with "-e" option. Run "cryfs_gui --help" command from the terminal to get a list of all
supported options.
