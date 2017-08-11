#### Imaging 
- [Disable checking the image before restoring?](#check-image)
- [Error saving large disks](#large-disks)

***

**<a name="check-image"></a>Disable checking the image before restoring?**

To disable image check before restoring.

You can add an option "-scr" to skip the image checking before restoring.

![](https://snag.gy/xs53yz.jpg)

***

**<a name="large-disks"></a>Error saving large disks**

If the following error happens:
> image write ERROR:Broken pipe

> split: output file suffixes exhausted

This means that Clonezilla has reached the maximum number of files it can generate.
You need to change the file size of each file generated to 500 or 1000. The default setting is 100 MB. (-i 100)

![](https://snag.gy/Zo5PmA.jpg)
