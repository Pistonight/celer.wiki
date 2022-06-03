This tutorial is about presets. Presets are pre-defined steps that you can reuse.

# Basic Syntax
Presets start with `_`, followed by a C++ like syntax with `<namespace>::<value>`. For example, `_Shrine::BoshKala` is the preset for Bosh Kala Shrine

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

<img width="299" alt="image" src="https://user-images.githubusercontent.com/44533763/171963421-2253f399-1b1f-4f85-aac0-14c4805dd87b.png">


# Extend Presets
Presets can also be further customized in the same way as regular steps. For example:
```yaml
_route:
- Section:
  - _Shrine::BoshKala:
      comment: do not windbomb
```
<img width="452" alt="image" src="https://user-images.githubusercontent.com/44533763/171963511-c93cf353-fb34-4fd7-840e-5a4067f1a935.png">

# Available Presets
To see what presets are available: https://celer.itntpiston.app/#/docs/presets