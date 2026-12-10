# Mastercam 2026 - GRBLHAL 3-Axis Post Processor

A custom 3-axis GRBLHAL post processor for Mastercam 2026.

## Features

- Compatible with Mastercam 2026.
- Designed for GRBLHAL-based 3-axis CNC machines.
- Safe Z-axis retract at program startup.
- Uses the `G91 G28 Z0.` command to return Z to the home position.
- Restores absolute positioning with `G90` before machining begins.

## Startup Sequence

```gcode
G90 G94
G17
G21
G40 G80
G91 G28 Z0.
G90
```

## Important Safety Notes

- Verify your machine's G28 reference position before running the program.
- Check Z-axis clearance and machine configuration.
- Test the post with caution before machining a real workpiece.

## Version

Mastercam 2026 - GRBLHAL - 3 Axis
