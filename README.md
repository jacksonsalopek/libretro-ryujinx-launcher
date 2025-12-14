# libretro-ryujinx-launcher

Based on [libretro-dolphin-launcher](https://github.com/RobLoach/libretro-dolphin-launcher) and [libretro-PCSX2-launcher](https://github.com/eduardomozart/libretro-pcsx2-launcher). 

Launch Nintendo Switch games through Ryujinx, directly from [RetroArch](http://www.libretro.com/).


## Installation

1. Compile the core
  ``` bash
  git clone https://github.com/jacksonsalopek/libretro-ryujinx-launcher
  cd libretro-ryujinx-launcher
  make
  ```

2. Copy the core file to the RetroArch cores directory. For example, to copy to the default core directory
  ``` bash
  cp ryujinx_launcher_libretro.so /usr/lib/libretro/ryujinx_launcher_libretro.so
  cp ryujinx_launcher_libretro.info /usr/share/libretro/info/ryujinx_launcher_libretro.info
  ```

3. Make sure Ryujinx is installed (via shell script in PATH1). If not, you have the option to use the Flatpak version. You should be able to run both of the following commands:

  ``` bash
  ryujinx
  ```
  or via flatpak
  
  ```
  flatpak run io.github.ryubing.Ryujinx
  ```


## Usage

1. Scan Nintendo Switch games in RetroArch

2. Associate your games with the Nintendo Switch (Ryujinx Launcher) core
  
3. And once done you should be able to launch and switch games directly from the RetroArch menu

4. Alternatively, you can run games through the command line
  ``` bash
  retroarch -L ryujinx_launcher_libretro.so PATH_TO.nsp
  ```

## Contributors

- [Rob Loach](http://github.com/robloach)
- [Alcaro](https://github.com/Alcaro)
- [Eduardo Mozart de Oliveira](https://github.com/coldscientist)
