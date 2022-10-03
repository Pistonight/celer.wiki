###### [Home](https://github.com/iTNTPiston/celer/wiki/) / [Tutorial](https://github.com/iTNTPiston/celer/wiki/%5BTutorial%5D-List-of-Pages#) / [Routing](https://github.com/iTNTPiston/celer/wiki/%5BTutorial%5D%5BRouting%5D-List-of-Pages#) / Presets for Shrines, Koroks, etc

This tutorial is about presets. Presets are pre-defined steps that you can reuse.

# Basic Syntax
Presets start with `_`, followed by a C++ like syntax with `_<namespace>::<value>`. For example, `_Shrine::BoshKala` is the preset for Bosh Kala Shrine

To use a preset, just write the preset name in the place of a step
```yaml
_route:
- Section:
  - _Shrine::BoshKala

## The above is the same as

_route:
- Section:
  - .loc(Bosh Kala):
      icon: shrine
      split-type: Shrine
      coord: [87.02, 122.52, 1658.71]
      time-override: 8
```

This renders into

![Preset Example 1](https://raw.githubusercontent.com/iTNTPiston/celer/main/packages/celer-wiki/src/Tutorial/Routing/./PresetExample1.png)


# Extend Presets
Presets can also be further customized in the same way as regular steps. For example:
```yaml
_route:
- Section:
  - _Shrine::BoshKala:
      comment: do not windbomb
```
![Preset Example 2](https://raw.githubusercontent.com/iTNTPiston/celer/main/packages/celer-wiki/src/Tutorial/Routing/./PresetExample2.png)

# Available Presets
To see what presets are available: https://celer.itntpiston.app/#/docs/presets


<hr/>

###### Previous: [Route, Sections, and Steps](https://github.com/iTNTPiston/celer/wiki/%5BTutorial%5D%5BRouting%5D-Route%2C-Sections%2C-and-Steps#) | Next: [Step Customization](https://github.com/iTNTPiston/celer/wiki/%5BTutorial%5D%5BRouting%5D-Step-Customization#)
