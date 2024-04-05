These steps must be done under Linux / Windows Subsystem for Linux (WSL).

## Dependencies

If you haven't done so already, install the dependencies called for by the [official Godot docs](https://docs.godotengine.org/en/4.2/contributing/development/compiling/compiling_for_linuxbsd.html)

1. Install [devkitPro](https://devkitpro.org/wiki/Getting_Started)
2. Manually compile Wii U Toolchain (wut) as per [their instructions on how to do so](https://github.com/devkitPro/wut/tree/master?tab=readme-ov-file#building-from-source). For the time being, this is necessary over simply getting it from `wiiu-dev` via devitPro pacman due to using some libraries that have not been synced to the devkitPro repositories.

## Getting the source code

1. Clone the repo<br>
   `git clone https://github.com/Homebrodot/Godot`
2. Navigate to the cloned repo<br>
   `cd Godot`
3. Checkout the `4.2` branch<br>
   `git checkout origin/4.2`

## Building

1. Run `scons platform=wiiu` in the root of the repo.
   Add `target=template_release` to the end to build for release, or `target=template_debug` to build for debug.


# Need help?

Either make an issue on this repo, or join the [Discord](https://discord.gg/mYzXDke5yv "Homebrodot - Godot Homebrew Hub")!