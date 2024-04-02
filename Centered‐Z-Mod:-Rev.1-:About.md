
# Centered-Z Mod: Rev.1
- Reduce / Eliminate Z-wobble
- Consistently Reliable Tram & Level
- Z Speed up to 3x Faster

#### Benefits of the Mod
- Resolves common tramming/leveling issues.
- Reduces Z Wobble / Z Banding.
- Increases resolution without speed loss. (w/ Lead screw change)
- Achieves much faster Z speeds.
- Reduces the likelihood of issues.
- Simple to perform and easy to reverse if not suitable.

#### Parts and Resources /Links Below
- **Main Components**:
  1. Right Hand Extruder Mount
  2. Upper Lead Screw Mount
  3. Lower Stepper Motor Mount

- **Additional Hardware Needed**:
  1. T-Nuts and Screws for mounting.
  2. Lead Screw Coupler (Oldham Coupler recommended).
  3. Stepper Motor Extension wires.

- **3D File Design Iterations**:
  3D Parts marked "Rev.X" are for iteration tracking (not in reference to a specific mod). "Final" indicates no further improvements planned.
  These are designed to fit on 2020/2040 Aluminum and should clear most roller and belt setups on the X gantry.
- **3D Files Availability**:
  - [Tinkercad (Login Required)](https://www.tinkercad.com/users/0RxhGZwzXXM-david-m-orlo)
  - [Thingiverse Designs](https://www.thingiverse.com/a_makers_life/designs)
  - [Printables Profile](https://www.printables.com/@DavidmOrlo_1689053)

#### Firmware or Hardware Changes
1. **Change Stepper Rotation Direction** (Choose one):
   - Marlin: Toggle True/False for Z Stepper in Config File.
   - Klipper: Add/remove '!' on the Z Stepper DIR line in Config File.
   - Hardware: Flip Stepper Wires ([Guide](https://www.youtube.com/watch?v=AgyNM7FQrmk)).

2. **Suggested Firmware Change**:
   - Increase Z Park Height (especially for 8mm Lead Screw).
   - Marlin: `#define Z_AFTER_HOMING  35`
   - Klipper: `z_hop: 35` (Please verify this setting).

#### Visual Resources
Get a closer look at the Rev.2 modifications with this picture gallery:
- [Centered-Z Photo Gallery](https://www.reddit.com/r/3Dprinting/comments/19266bk/cartesian_centered_z_mod_tramming_and_z_wobble)
- [Short Video Clip](https://www.youtube.com/watch?v=bj_Ha_a9KHw)
- [David Orlo's YouTube Channel](https://www.youtube.com/@DavidMiOo)
