# Basic setup requirements
* v86 can be built withing a Linux environment (Such as [Ubuntu](https://www.ubuntu.com/download/desktop))
* You will need java install, for Ubuntu type `sudo apt install default-jdk`
* Git installed on your system (You may also download the repository from GitHub as a zip and change your working directory to the extracted archive)

## Building for GUI usage (making index.html work)
To build v86 for GUI usage like you see at [Copy's Website](https://copy.sh/v86/) you first want to clone the repository with `git clone https://github.com/copy/v86.git && cd v86` then download the closure compiler and unzip it
```
wget -P closure-compiler https://dl.google.com/closure-compiler/compiler-latest.zip
unzip -d closure-compiler closure-compiler/compiler-latest.zip *.jar
```
After that just run `make build/v86_all.js`

## Building for Embedded use
To build v86 for embedded use simply follow the instructions for building with a GUI up until the build command, at which point type `make build/libv86.js` instead. 
There is no GUI to use the embedded version and it must instead be used with the [API](https://github.com/copy/v86/blob/master/docs/api.md) Here's a sample usecase for the API to get you started:
```javascript
var emulator = new V86Starter({
    screen_container: document.getElementById("screen_container"),
    bios: {
        url: "../../bios/seabios.bin",
    },
    vga_bios: {
        url: "../../bios/vgabios.bin",
    },
    cdrom: {
        url: "../../images/linux.iso",
    },
    autostart: true,
});
```

## Optional Build Flags
v86 has a few oponal build flags
* `useacpi=true` By appending this to the end of your build command it will build the emulator with ACPI support, this will break some operating systems, but fix others (most notably Windows XP) example build: `make build/libv86.js enableacpi=true`