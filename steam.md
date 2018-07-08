**script.bat**
taskkill /F /IM srcds.exe
cd C:\steamcmd
steamcmd.exe +runscript script.txt
START /B C:\garrysmod\srcds.exe -console -port 27015 -game garrysmod +map gm_flatgrass +maxplayers 10

**script.txt**
login anonymous
force_install_dir C:\garrysmod
app_update 4020
app_update 4020 validate
quit