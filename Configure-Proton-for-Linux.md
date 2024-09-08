We need to tell Proton to call the winhttp.dll library, because that's how BepInEx gets injected into the game.

### Install protontricks
- For Ubuntu, Debian...
```
sudo apt-get update
sudo apt install -y protontricks
```
- For Archlinux, Manjaro...
```
sudo pacman -Sy protontricks
```
- For Fedora, CentOS, RedHat...
```
sudo dnf install -y protontricks
```

### Configure Protontricks for Legion TD 2
- Make sure you have installed Legion TD 2
- Run
```
protontricks --gui
```
- Select Legion TD 2  
![image](https://github.com/user-attachments/assets/c56efcd8-2b05-4f7c-82ab-8abb3b525593)
- Ignore eventual error messages and press OK
- Select `Select the default wineprefix` and press OK 
![image](https://github.com/user-attachments/assets/c4163b7a-6e18-47b6-8e6e-1c859fe2ddd6)
- Select `Run winecfg` and press OK  
![image](https://github.com/user-attachments/assets/b8efcd0f-b4cf-4f63-8420-326633091189)
- In the configuration window, go inside the `Libraries` tab, and type `winhttp` in the `New override for library:` field  
![image](https://github.com/user-attachments/assets/885a66a5-174d-4392-8919-dd56eb917ca3)
- Press `Add` just next to the field where you entered `winhttp`
- Press `Apply` at the bottom, and press `Ok`
- Press `Cancel` twice, each time the previous windows appear

### Configure Steam
- Inside Steam, right click on `Legion TD 2` in your library, and click `Properties`
- Go inside the `Compatibility` tab
- Check `Force the use of a specific Steam Play compatibility tool`, and select `Proton Experimental`  
![image](https://github.com/user-attachments/assets/6bbedff2-d14d-45c2-bfce-6207e43303f6)

### Run the game
Now, the game may need to re-download some file. But once it is done, you can run Legion TD 2 from your Steam library, and it should work perfectly, with the Mods menu appearing correctly in your options!