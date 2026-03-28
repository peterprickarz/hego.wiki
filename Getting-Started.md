# License requirements
You need to have a full Houdini FX, Core or commercial Houdini Engine license to use this integration of Houdini Engine

# Houdini
Make sure you have the correct Houdini version installed. Currently 21.0.631. It may work with other versions, but that's what it's built with. It works on Windows and Linux. Linux testing is done on Linux Mint, so other distros may have issues. Please create an issue on github or let us know on the discord if you run into issues.

# Installation
Simply download the release and unzip into your Godot project. In the project settings, make sure to enable the `HEGo` addon under the `Plugins` tab, as well as setting your Houdini installation path(Just filter by `Houdini Installation Path` under the `General` tab). For Windows, it should look something like `C:/Program Files/Side Effects Software/Houdini 21.0.631`, on Linux `/opt/hfs21.0.631`

You'll need to restart Godot after enabling the plugin.

### Alternatively, use the git submodule method:
```bash
# Add HEGo as a submodule in your Godot project
git submodule add -b release https://github.com/peterprickarz/hego.git addons/hego
git submodule update --init --recursive
```

# Examples
The demo folder in the repo contains the project I use for testing/development. Even if you just download the binaries, I'd still recommend to take a look at this demo project. The demo project also comes with [Terrain3D](https://github.com/TokisanGames/Terrain3D) installed and contains examples for generating terrains using Terrain3D.