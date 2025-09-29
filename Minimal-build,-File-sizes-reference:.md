Compare how changes might affect binary and lib sizes, with options added/removed. 

*I built more than 100 iterations before I started indexing each buildNUMBER in the results*
*These are the smallest sizes I've achieved* But I'm sure I've missed some improvements on squeezing them a bit more*
*Note adding option: LTO directly to configure in to mythtv/ffmpeg is not currently working for me.*I tested --flto=auto with native building on hosts and it does work, just not here in cross building, but the sizes are not that much smaller.

### Current results for Mythtv:

<code>
$ ls -alSh /usr/bin/myth*
-rwxr-xr-x    1 root     root        2.3M Sep 29 14:00 /usr/bin/mythfrontend
-rwxr-xr-x    1 root     root        1.8M Sep 29 14:00 /usr/bin/mythbackend
-rwxr-xr-x    1 root     root      329.4K Sep 29 14:00 /usr/bin/mythcommflag
-rwxr-xr-x    1 root     root      309.8K Sep 29 14:00 /usr/bin/mythtranscode
-rwxr-xr-x    1 root     root      277.5K Sep 29 14:00 /usr/bin/mythffmpeg
-rwxr-xr-x    1 root     root      241.4K Sep 29 14:00 /usr/bin/mythtv-setup
-rwxr-xr-x    1 root     root      189.4K Sep 29 14:00 /usr/bin/mythutil
-rwxr-xr-x    1 root     root      145.4K Sep 29 14:00 /usr/bin/mythfilldatabase
-rwxr-xr-x    1 root     root      142.7K Sep 29 14:00 /usr/bin/mythffprobe
-rwxr-xr-x    1 root     root      137.4K Sep 29 14:00 /usr/bin/mythlcdserver
-rwxr-xr-x    1 root     root      129.4K Sep 29 14:00 /usr/bin/mythexternrecorder
-rwxr-xr-x    1 root     root      117.8K Sep 29 14:00 /usr/bin/mythreplex
-rwxr-xr-x    1 root     root       81.4K Sep 29 14:00 /usr/bin/mythwelcome
-rwxr-xr-x    1 root     root       57.4K Sep 29 14:00 /usr/bin/mythshutdown
-rwxr-xr-x    1 root     root       49.4K Sep 29 14:00 /usr/bin/mythmetadatalookup
-rwxr-xr-x    1 root     root       37.4K Sep 29 14:00 /usr/bin/mythavtest
-rwxr-xr-x    1 root     root       37.4K Sep 29 14:00 /usr/bin/mythfilerecorder
-rwxr-xr-x    1 root     root       37.4K Sep 29 14:00 /usr/bin/mythscreenwizard
-rwxr-xr-x    1 root     root       25.4K Sep 29 14:00 /usr/bin/mythccextractor
-rwxr-xr-x    1 root     root       25.4K Sep 29 14:00 /usr/bin/mythmediaserver
-rwxr-xr-x    1 root     root       25.4K Sep 29 14:00 /usr/bin/mythpreviewgen
-rwxr-xr-x    1 root     root       21.4K Sep 29 14:00 /usr/bin/mythjobqueue
$ ls -alSLh /usr/lib/libmyth*.so.*
-rwxr-xr-x    1 root     root        8.2M Sep 29 14:00 /usr/lib/libmythavcodec.so.61
-rwxr-xr-x    1 root     root        8.2M Sep 29 14:00 /usr/lib/libmythavcodec.so.61.19.100
-rwxr-xr-x    1 root     root        6.5M Sep 29 14:00 /usr/lib/libmythtv-35.so.35
-rwxr-xr-x    1 root     root        6.5M Sep 29 14:00 /usr/lib/libmythtv-35.so.35.0
-rwxr-xr-x    1 root     root        6.5M Sep 29 14:00 /usr/lib/libmythtv-35.so.35.0.0
-rwxr-xr-x    1 root     root        2.6M Sep 29 14:00 /usr/lib/libmythavfilter.so.10
-rwxr-xr-x    1 root     root        2.6M Sep 29 14:00 /usr/lib/libmythavfilter.so.10.4.100
-rwxr-xr-x    1 root     root        2.3M Sep 29 14:00 /usr/lib/libmythexiv2-0.28.so.35
-rwxr-xr-x    1 root     root        2.3M Sep 29 14:00 /usr/lib/libmythexiv2-0.28.so.35.0
-rwxr-xr-x    1 root     root        2.3M Sep 29 14:00 /usr/lib/libmythexiv2-0.28.so.35.0.0
-rwxr-xr-x    1 root     root        2.0M Sep 29 14:00 /usr/lib/libmythbase-35.so.35
-rwxr-xr-x    1 root     root        2.0M Sep 29 14:00 /usr/lib/libmythbase-35.so.35.0
-rwxr-xr-x    1 root     root        2.0M Sep 29 14:00 /usr/lib/libmythbase-35.so.35.0.0
-rwxr-xr-x    1 root     root        2.0M Sep 29 14:00 /usr/lib/libmythavformat.so.61
-rwxr-xr-x    1 root     root        2.0M Sep 29 14:00 /usr/lib/libmythavformat.so.61.7.100
-rwxr-xr-x    1 root     root        1.5M Sep 29 14:00 /usr/lib/libmythui-35.so.35
-rwxr-xr-x    1 root     root        1.5M Sep 29 14:00 /usr/lib/libmythui-35.so.35.0
-rwxr-xr-x    1 root     root        1.5M Sep 29 14:00 /usr/lib/libmythui-35.so.35.0.0
-rwxr-xr-x    1 root     root      877.3K Sep 29 14:00 /usr/lib/libmythmetadata-35.so.35
-rwxr-xr-x    1 root     root      877.3K Sep 29 14:00 /usr/lib/libmythmetadata-35.so.35.0
-rwxr-xr-x    1 root     root      877.3K Sep 29 14:00 /usr/lib/libmythmetadata-35.so.35.0.0
-rwxr-xr-x    1 root     root      637.8K Sep 29 14:00 /usr/lib/libmythupnp-35.so.35
-rwxr-xr-x    1 root     root      637.8K Sep 29 14:00 /usr/lib/libmythupnp-35.so.35.0
-rwxr-xr-x    1 root     root      637.8K Sep 29 14:00 /usr/lib/libmythupnp-35.so.35.0.0
-rwxr-xr-x    1 root     root      453.3K Sep 29 14:00 /usr/lib/libmythavutil.so.59
-rwxr-xr-x    1 root     root      453.3K Sep 29 14:00 /usr/lib/libmythavutil.so.59.39.100
-rwxr-xr-x    1 root     root      401.3K Sep 29 14:00 /usr/lib/libmyth-35.so.35
-rwxr-xr-x    1 root     root      401.3K Sep 29 14:00 /usr/lib/libmyth-35.so.35.0
-rwxr-xr-x    1 root     root      401.3K Sep 29 14:00 /usr/lib/libmyth-35.so.35.0.0
-rwxr-xr-x    1 root     root      353.3K Sep 29 14:00 /usr/lib/libmythswscale.so.8
-rwxr-xr-x    1 root     root      353.3K Sep 29 14:00 /usr/lib/libmythswscale.so.8.3.100
-rwxr-xr-x    1 root     root      149.3K Sep 29 14:00 /usr/lib/libmythprotoserver-35.so.35
-rwxr-xr-x    1 root     root      149.3K Sep 29 14:00 /usr/lib/libmythprotoserver-35.so.35.0
-rwxr-xr-x    1 root     root      149.3K Sep 29 14:00 /usr/lib/libmythprotoserver-35.so.35.0.0
-rwxr-xr-x    1 root     root       73.3K Sep 29 14:00 /usr/lib/libmythswresample.so.5
-rwxr-xr-x    1 root     root       73.3K Sep 29 14:00 /usr/lib/libmythswresample.so.5.3.100
-rwxr-xr-x    1 root     root       65.3K Sep 29 14:00 /usr/lib/libmythavdevice.so.61
-rwxr-xr-x    1 root     root       65.3K Sep 29 14:00 /usr/lib/libmythavdevice.so.61.3.100
-rwxr-xr-x    1 root     root       33.3K Sep 29 14:00 /usr/lib/libmythservicecontracts-35.so.35
-rwxr-xr-x    1 root     root       33.3K Sep 29 14:00 /usr/lib/libmythservicecontracts-35.so.35.0
-rwxr-xr-x    1 root     root       33.3K Sep 29 14:00 /usr/lib/libmythservicecontracts-35.so.35.0.0
-rwxr-xr-x    1 root     root       29.2K Sep 29 14:00 /usr/lib/libmythpostproc.so.58
-rwxr-xr-x    1 root     root       29.2K Sep 29 14:00 /usr/lib/libmythpostproc.so.58.3.100
</code>

### Current results for QT:
<code>
$ ls -alSLh /usr/lib/libQt*.so.*
-rwxr-xr-x    1 root     root        4.4M Sep 29 14:00 /usr/lib/libQt5Widgets.so.5
-rwxr-xr-x    1 root     root        4.4M Sep 29 14:00 /usr/lib/libQt5Widgets.so.5.15
-rwxr-xr-x    1 root     root        4.4M Sep 29 14:00 /usr/lib/libQt5Widgets.so.5.15.14
-rwxr-xr-x    1 root     root        4.4M Sep 29 14:00 /usr/lib/libQt5Core.so.5
-rwxr-xr-x    1 root     root        4.4M Sep 29 14:00 /usr/lib/libQt5Core.so.5.15
-rwxr-xr-x    1 root     root        4.4M Sep 29 14:00 /usr/lib/libQt5Core.so.5.15.14
-rwxr-xr-x    1 root     root        3.5M Sep 29 14:00 /usr/lib/libQt5Gui.so.5
-rwxr-xr-x    1 root     root        3.5M Sep 29 14:00 /usr/lib/libQt5Gui.so.5.15
-rwxr-xr-x    1 root     root        3.5M Sep 29 14:00 /usr/lib/libQt5Gui.so.5.15.14
-rwxr-xr-x    1 root     root        1.0M Sep 29 14:00 /usr/lib/libQt5Network.so.5
-rwxr-xr-x    1 root     root        1.0M Sep 29 14:00 /usr/lib/libQt5Network.so.5.15
-rwxr-xr-x    1 root     root        1.0M Sep 29 14:00 /usr/lib/libQt5Network.so.5.15.14
-rwxr-xr-x    1 root     root      313.4K Sep 29 14:00 /usr/lib/libQt5EglFSDeviceIntegration.so.5
-rwxr-xr-x    1 root     root      313.4K Sep 29 14:00 /usr/lib/libQt5EglFSDeviceIntegration.so.5.15
-rwxr-xr-x    1 root     root      313.4K Sep 29 14:00 /usr/lib/libQt5EglFSDeviceIntegration.so.5.15.14
-rwxr-xr-x    1 root     root      281.2K Sep 29 14:00 /usr/lib/libQt5PrintSupport.so.5
-rwxr-xr-x    1 root     root      281.2K Sep 29 14:00 /usr/lib/libQt5PrintSupport.so.5.15
-rwxr-xr-x    1 root     root      281.2K Sep 29 14:00 /usr/lib/libQt5PrintSupport.so.5.15.14
-rwxr-xr-x    1 root     root      261.3K Sep 29 14:00 /usr/lib/libQt5EglFsKmsSupport.so.5
-rwxr-xr-x    1 root     root      261.3K Sep 29 14:00 /usr/lib/libQt5EglFsKmsSupport.so.5.15
-rwxr-xr-x    1 root     root      261.3K Sep 29 14:00 /usr/lib/libQt5EglFsKmsSupport.so.5.15.14
-rwxr-xr-x    1 root     root      245.3K Sep 29 14:00 /usr/lib/libQt5OpenGL.so.5
-rwxr-xr-x    1 root     root      245.3K Sep 29 14:00 /usr/lib/libQt5OpenGL.so.5.15
-rwxr-xr-x    1 root     root      245.3K Sep 29 14:00 /usr/lib/libQt5OpenGL.so.5.15.14
-rwxr-xr-x    1 root     root      221.5K Sep 29 14:00 /usr/lib/libQt5Test.so.5
-rwxr-xr-x    1 root     root      221.5K Sep 29 14:00 /usr/lib/libQt5Test.so.5.15
-rwxr-xr-x    1 root     root      221.5K Sep 29 14:00 /usr/lib/libQt5Test.so.5.15.14
-rwxr-xr-x    1 root     root      181.2K Sep 29 14:00 /usr/lib/libQt5Xml.so.5
-rwxr-xr-x    1 root     root      181.2K Sep 29 14:00 /usr/lib/libQt5Xml.so.5.15
-rwxr-xr-x    1 root     root      181.2K Sep 29 14:00 /usr/lib/libQt5Xml.so.5.15.14
-rwxr-xr-x    1 root     root      165.3K Sep 29 14:00 /usr/lib/libQt5Sql.so.5
-rwxr-xr-x    1 root     root      165.3K Sep 29 14:00 /usr/lib/libQt5Sql.so.5.15
-rwxr-xr-x    1 root     root      165.3K Sep 29 14:00 /usr/lib/libQt5Sql.so.5.15.14
-rwxr-xr-x    1 root     root       21.3K Sep 29 14:00 /usr/lib/libQt5Concurrent.so.5
-rwxr-xr-x    1 root     root       21.3K Sep 29 14:00 /usr/lib/libQt5Concurrent.so.5.15
-rwxr-xr-x    1 root     root       21.3K Sep 29 14:00 /usr/lib/libQt5Concurrent.so.5.15.14

$ ls -alSLh /usr/lib/qt/plugins/*/
/usr/lib/qt/plugins/bearer/:
total 37K    
-rwxr-xr-x    1 root     root       37.2K Sep 29 14:00 libqgenericbearer.so
drwxr-xr-x    2 root     root        1.0K Sep 29 14:00 .
drwxr-xr-x    9 root     root        1.0K Sep 29 13:29 ..

/usr/lib/qt/plugins/egldeviceintegrations/:
total 123K   
-rwxr-xr-x    1 root     root       65.2K Sep 29 14:00 libqeglfs-kms-integration.so
-rwxr-xr-x    1 root     root       37.2K Sep 29 14:00 libqeglfs-kms-egldevice-integration.so
-rwxr-xr-x    1 root     root       21.2K Sep 29 14:00 libqeglfs-emu-integration.so
drwxr-xr-x    2 root     root        1.0K Sep 29 14:00 .
drwxr-xr-x    9 root     root        1.0K Sep 29 13:29 ..

/usr/lib/qt/plugins/generic/:
total 250K   
-rwxr-xr-x    1 root     root       57.2K Sep 29 14:00 libqevdevtouchplugin.so
-rwxr-xr-x    1 root     root       45.2K Sep 29 14:00 libqevdevkeyboardplugin.so
-rwxr-xr-x    1 root     root       41.2K Sep 29 14:00 libqlibinputplugin.so
-rwxr-xr-x    1 root     root       41.2K Sep 29 14:00 libqtuiotouchplugin.so
-rwxr-xr-x    1 root     root       33.2K Sep 29 14:00 libqevdevmouseplugin.so
-rwxr-xr-x    1 root     root       33.2K Sep 29 14:00 libqevdevtabletplugin.so
drwxr-xr-x    2 root     root        1.0K Sep 29 14:00 .
drwxr-xr-x    9 root     root        1.0K Sep 29 13:29 ..

/usr/lib/qt/plugins/imageformats/:
total 52K    
-rwxr-xr-x    1 root     root       29.2K Sep 29 14:00 libqjpeg.so
-rwxr-xr-x    1 root     root       21.2K Sep 29 14:00 libqico.so
drwxr-xr-x    2 root     root        1.0K Sep 29 14:00 .
drwxr-xr-x    9 root     root        1.0K Sep 29 13:29 ..

/usr/lib/qt/plugins/platforminputcontexts/:
total 17K    
-rwxr-xr-x    1 root     root       17.2K Sep 29 14:00 libcomposeplatforminputcontextplugin.so
drwxr-xr-x    2 root     root        1.0K Sep 29 14:00 .
drwxr-xr-x    9 root     root        1.0K Sep 29 13:29 ..

/usr/lib/qt/plugins/platforms/:
total 451K   
-rwxr-xr-x    1 root     root      141.4K Sep 29 14:00 libqvnc.so
-rwxr-xr-x    1 root     root      109.4K Sep 29 14:00 libqminimalegl.so
-rwxr-xr-x    1 root     root      105.4K Sep 29 14:00 libqoffscreen.so
-rwxr-xr-x    1 root     root       85.4K Sep 29 14:00 libqminimal.so
-rwxr-xr-x    1 root     root        9.2K Sep 29 14:00 libqeglfs.so
drwxr-xr-x    2 root     root        1.0K Sep 29 14:00 .
drwxr-xr-x    9 root     root        1.0K Sep 29 13:29 ..

/usr/lib/qt/plugins/sqldrivers/:
total 949K   
-rwxr-xr-x    1 root     root      896.1K Sep 29 14:00 libqsqlite.so
-rwxr-xr-x    1 root     root       53.2K Sep 29 14:00 libqsqlmysql.so
drwxr-xr-x    2 root     root        1.0K Sep 29 14:00 .
drwxr-xr-x    9 root     root        1.0K Sep 29 13:29 ..
$ clar
-sh: clar: not found
$ ls -alSLh /usr/lib/qt/plugins/*/
/usr/lib/qt/plugins/bearer/:
total 37K    
-rwxr-xr-x    1 root     root       37.2K Sep 29 14:00 libqgenericbearer.so
drwxr-xr-x    2 root     root        1.0K Sep 29 14:00 .
drwxr-xr-x    9 root     root        1.0K Sep 29 13:29 ..

/usr/lib/qt/plugins/egldeviceintegrations/:
total 123K   
-rwxr-xr-x    1 root     root       65.2K Sep 29 14:00 libqeglfs-kms-integration.so
-rwxr-xr-x    1 root     root       37.2K Sep 29 14:00 libqeglfs-kms-egldevice-integration.so
-rwxr-xr-x    1 root     root       21.2K Sep 29 14:00 libqeglfs-emu-integration.so
drwxr-xr-x    2 root     root        1.0K Sep 29 14:00 .
drwxr-xr-x    9 root     root        1.0K Sep 29 13:29 ..

/usr/lib/qt/plugins/generic/:
total 250K   
-rwxr-xr-x    1 root     root       57.2K Sep 29 14:00 libqevdevtouchplugin.so
-rwxr-xr-x    1 root     root       45.2K Sep 29 14:00 libqevdevkeyboardplugin.so
-rwxr-xr-x    1 root     root       41.2K Sep 29 14:00 libqlibinputplugin.so
-rwxr-xr-x    1 root     root       41.2K Sep 29 14:00 libqtuiotouchplugin.so
-rwxr-xr-x    1 root     root       33.2K Sep 29 14:00 libqevdevmouseplugin.so
-rwxr-xr-x    1 root     root       33.2K Sep 29 14:00 libqevdevtabletplugin.so
drwxr-xr-x    2 root     root        1.0K Sep 29 14:00 .
drwxr-xr-x    9 root     root        1.0K Sep 29 13:29 ..

/usr/lib/qt/plugins/imageformats/:
total 52K    
-rwxr-xr-x    1 root     root       29.2K Sep 29 14:00 libqjpeg.so
-rwxr-xr-x    1 root     root       21.2K Sep 29 14:00 libqico.so
drwxr-xr-x    2 root     root        1.0K Sep 29 14:00 .
drwxr-xr-x    9 root     root        1.0K Sep 29 13:29 ..

/usr/lib/qt/plugins/platforminputcontexts/:
total 17K    
-rwxr-xr-x    1 root     root       17.2K Sep 29 14:00 libcomposeplatforminputcontextplugin.so
drwxr-xr-x    2 root     root        1.0K Sep 29 14:00 .
drwxr-xr-x    9 root     root        1.0K Sep 29 13:29 ..

/usr/lib/qt/plugins/platforms/:
total 451K   
-rwxr-xr-x    1 root     root      141.4K Sep 29 14:00 libqvnc.so
-rwxr-xr-x    1 root     root      109.4K Sep 29 14:00 libqminimalegl.so
-rwxr-xr-x    1 root     root      105.4K Sep 29 14:00 libqoffscreen.so
-rwxr-xr-x    1 root     root       85.4K Sep 29 14:00 libqminimal.so
-rwxr-xr-x    1 root     root        9.2K Sep 29 14:00 libqeglfs.so
drwxr-xr-x    2 root     root        1.0K Sep 29 14:00 .
drwxr-xr-x    9 root     root        1.0K Sep 29 13:29 ..

/usr/lib/qt/plugins/sqldrivers/:
total 949K   
-rwxr-xr-x    1 root     root      896.1K Sep 29 14:00 libqsqlite.so
-rwxr-xr-x    1 root     root       53.2K Sep 29 14:00 libqsqlmysql.so
drwxr-xr-x    2 root     root        1.0K Sep 29 14:00 .
drwxr-xr-x    9 root     root        1.0K Sep 29 13:29 ..
</code>
