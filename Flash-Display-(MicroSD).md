To flash the display using a MicroSD card, the MicroSD card has to be formatted properly.

* FileSystem: FAT32
* Allocation Unit Size: 4096

## Prepare MicroSD Card

### Windows
Open a command prompt and use the following command.

**WARNING**

**Be sure to use the correct driver letter**

**The command deletes everything on the MicroSD card.**


<pre>format [MicroSD Disk Letter] /q /fs:fat32 /a:4096</pre>