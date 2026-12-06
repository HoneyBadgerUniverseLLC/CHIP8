# Maintenance review — December 2026

Preserve the MIT-licensed emulator, source-built CDP1802 firmware and native
CHIP-8 toolchain. Do not conflate the reconstructed firmware with a byte-exact
historical ROM. See the provenance notices and VIP technical reference.

## First pass

- Baseline: 374 tests on macOS, one skipped. After loopback web request
  hardening: 376 tests, one skipped. Host/origin and content-type checks,
  request limits and strict keypad validation are regression-tested.
- Installed wheel previously lacked the program library. Include all 23
  listings in the wheel and resolve them without a checkout.
- Add Python 3.10/3.13 test matrix and isolated installed-wheel checks.
  Platform results must be recorded before a new release.

## Next qualification

- Compare CPU instruction flags, cycle accounting, DMA and interrupts with
  hardware documentation and licensed test fixtures.
- Review CHIP-8/SuperChip quirks, timer cadence and key-wait behavior.
- Verify desktop, X11, terminal and browser usability separately.
- Check ROM and assembly input bounds, include paths, file operations,
  snapshot memory limits, and frontend error handling.
- Verify reproducible wheel/source archives and installation on each supported
  platform; record actual GTK availability and skipped tests.
- Define a Studio 33 external assembler/debugger adapter and HB Link artifact
  exchange. No emulator duplication, automatic execution or network exposure.

This is an ongoing review, not a certification or an announced release.

## Cross-platform qualification

The Windows console backend now uses msvcrt input and restores the original
console mode after enabling VT output. Linux, macOS and Windows Python 3.10
and 3.13 CI passed at f87fadf; installed-wheel checks passed. Local suite: 378
tests, one skipped. Native interactive Windows console behavior still needs
a manual smoke test; no such test is claimed.
