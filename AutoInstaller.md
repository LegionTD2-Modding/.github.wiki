The mod manager is super easy to install, and all scripts/packages are signed \
[![Verify Signatures](https://github.com/LegionTD2-Modding/.github/actions/workflows/verify-signatures.yml/badge.svg)](https://github.com/LegionTD2-Modding/.github/actions/workflows/verify-signatures.yml)

# Install
First, install the game through Steam

## Windows
Download and run the installer: [LTD2Mods.ps1](https://raw.githubusercontent.com/LegionTD2-Modding/.github/main/mods/LTD2Mods.ps1)

## Linux 
- Right click on the game in your library, go to `Properties` and inside the `Compatibility` tab
- Check `Force the use of a specific Steam Play compatibility tool` and select `Proton Experimental`
- Open a terminal and run either: 
  - Using `curl`: \
```curl -sSL https://raw.githubusercontent.com/LegionTD2-Modding/.github/main/mods/LTD2Mods.sh | bash```
  - Using `wget`: \
```wget -O - https://raw.githubusercontent.com/LegionTD2-Modding/.github/main/mods/LTD2Mods.sh | bash```  
- Finally [follow this quick guide](Configure-Proton-for-Linux) to setup Proton correctly

# Uninstall
## Windows
Download and run the uninstaller: [Uninstall_LTD2Mods.ps1](https://raw.githubusercontent.com/LegionTD2-Modding/.github/main/mods/Uninstall_LTD2Mods.ps1)

## Linux
Open a terminal and run: 
- Using `curl`: \
```curl -sSL https://raw.githubusercontent.com/LegionTD2-Modding/.github/main/mods/Uninstall_LTD2Mods.sh | bash```
- Using `wget`: \
```wget -O - https://raw.githubusercontent.com/LegionTD2-Modding/.github/main/mods/Uninstall_LTD2Mods.sh | bash```

# Troubleshooting 
If the game does not start on the first try, simply restart Steam and retry again. On some systems, the first start is only used to generate the mods configurations.
