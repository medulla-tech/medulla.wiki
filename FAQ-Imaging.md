#### Imaging 
- [Disable checking the image before restoring?](#check-image)
- [Error saving large disks](#large-disks)
- [Unlink an imaging server from an entity](#unlink-imaging)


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

***

**<a name="unlink-imaging"></a>Unlink an imaging server from an entity**

Connect to the imaging database and show the imaging servers configured
<pre>root@pulse01:~# mysql imaging
MariaDB [imaging]> SELECT id,name,url,associated,fk_entity FROM ImagingServer;<br>
+----+----------------------+---------------------------------------+------------+-----------+
| id | name                 | url                                   | associated | fk_entity |
+----+----------------------+---------------------------------------+------------+-----------+
|  1 | Local imaging server | https://192.168.56.2:9990/imaging_api |          1 |         1 |
+----+----------------------+---------------------------------------+------------+-----------+</pre>

To unlink Local imaging server (id=1) from entity 1 (fk_entity=1):
<pre>MariaDB [imaging]> UPDATE ImagingServer SET associated=0 WHERE id=1;

MariaDB [imaging]> SELECT id,name,url,associated,fk_entity FROM ImagingServer;
+----+----------------------+---------------------------------------+------------+-----------+
| id | name                 | url                                   | associated | fk_entity |
+----+----------------------+---------------------------------------+------------+-----------+
|  1 | Local imaging server | https://192.168.56.2:9990/imaging_api |          0 |         1 |
+----+----------------------+---------------------------------------+------------+-----------+</pre>