## Configuration
In the `configs` folder of the minecraft installation, create a folder called `mod-director`.
Every file in there will now be a configuration for the mod director. These files need to follow a certain scheme, for more info on that, see [here](https://github.com/Janrupf/mod-director/wiki/Supported-mod-file-types).

In general, the structure might look like this:
```
.minecraft
|- config
  |- mod-director
    |- optifine.url.json
    |- jei.curse.json
  |- another-mod
|- resourcepacks
|- shaderpacks
```