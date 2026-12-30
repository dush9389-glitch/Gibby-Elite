# Gibby Elite

This repository tracks release notes and test results. Source files and local builds are excluded from this public copy.

## Version log

| Version | Changes | Verification |
| --- | --- | --- |
| X5.1 | Manual aim baseline | No hardware result recorded here |
| X5.2 PC | Added a Menu shortcut and timing diagnostics. Optic follows Weapons. HAVOC Turbo follows Optic when HAVOC is selected. | Menu navigation simulated for 23 weapon entries. Full compilation and device testing pending. |

## Recording a test

For each change, record the version, compiler version, device firmware, expected behavior, observed result and pass/fail status. Distinguish simulations from physical device tests.

### X5.2 PC checks still open

- [ ] Compile the complete source in Zen Studio and record warnings and errors.
- [ ] Verify the menu shortcut and both weapon slots on the device.
- [ ] Check that switching away from HAVOC hides the Turbo setting.
- [ ] Measure actual loop intervals in Device Monitor and check controller reconnection.

A requested loop interval is not a measurement of game frame rate.
