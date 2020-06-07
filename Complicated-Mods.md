## Complicated mods
While we give our best to correctly inject mods into forge or other mod loaders, some might require a few hacks to work. Those are disabled by default, and need to be enabled in the respective configuration file for the mod.

### Launchwrapper Tweakers with low tweak order (e.g. OptiFine)
Some mods require to be injected before forge itself. This is not possible without manipulating the LaunchClassLoader, and thus requires a special entry in the `options` key:
```json
{
    "url": "https://my-core-mod.com/download/mod.jar",
    "options": {
        "launchwrapperTweakerForceNext": true
    }
}
```

Practical example (uses `follows` key, not required for `"launchwrapperTweakerForceNext"`):
```json
{
    "url": "http://optifine.net/adloadx?f=OptiFine_1.12.2_HD_U_F5.jar",
    "follows": ["Download OptiFine_1.12.2_HD_U_F5.jar"],
    "fileName": "Optifine_1.12.2_HD_U_F5.jar",
    "options": {
        "launchwrapperTweakerForceNext": true
    }
}
```
_This feature is supported in version 1.0+_