These steps must be performed under Linux / Windows Subsystem for Linux (WSL), or macOS.

## Dependencies

If you haven't done so already, install the dependencies called for by the
[official Godot docs](https://docs.godotengine.org/en/2.1/development/compiling/compiling_for_x11.html)

- Install [pspdev]
    <details>

    ```bash
    # Clone the repository
    git clone https://github.com/pspdev/pspdev
    cd pspdev

    # Bootstrap
    # replace this with the distro you are using
    # options are: `arch`, `debian-ubuntu`, `fedora`, `gentoo`, `mac-os`
    ./prepare-debian-ubuntu.sh

    # Add to PATH (add this to ~/.bashrc for persistence after reboot)
    export PSPDEV=~/pspdev
    export PATH=$PATH:$PSPDEV/bin # add pspdev tool to $PATH

    # Finish install
    ./build-all.sh
    ```

    </details>

## Getting the source code

1. Clone the repo<br>
   `git clone https://github.com/Homebrodot/Godot`
2. Navigate to the cloned repo<br>
   `cd Godot`
3. Checkout the `main/2.1` branch<br>
   `git checkout origin/main/2.1`

## Building

1. Run `scons platform=psp` in the root of the repo.
   Add `target=release` to the end to build for release instead of debug.

# Exporting for PlayStation Portable

1. Go to `export` -> `Linux` -> `Export zip/pck` and name the file `data.pck`
2. Create a folder on your PSP in `/PSP/GAME/` and call it whatever you like
3. Drop the `EBOOT.PBP` file into that folder
4. Copy the `data.pck` file in that same folder

When updating the game on the PSP, just replacing the `data.pck` file is enough.

The [editor releases] add a `PSP` exporter to the list -
it will generate a homebrew `EBOOT.PBP` file that can be copied to your PSP under `PSP/GAME`.

# Need help?

Either make an issue on this repo, or join the [Discord](https://discordapp.com/invite/yUC3rUk "Homebrodot - Godot Homebrew Hub")!

[editor releases]:https://github.com/Homebrodot/godot/releases/latest
[pspdev]:https://pspdev.github.io/
