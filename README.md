# Origin Corne (ZMK)

ZMK config for a Corne (no display), updated to a DYA Studio-compatible ZMK setup.

## What changed

- Upgraded manifest to use `cormoran/zmk` branch `main+dya` (ZMK 4.1-based DYA stack)
- Switched build workflow to `cormoran/zmk/.github/workflows/build-user-config.yml@main+dya`
- Enabled ZMK Studio + DYA Studio RPC modules in `config/corne.conf`
- Added `studio-rpc-usb-uart` snippet + Studio build args for `corne_left` in `build.yaml`
- Added a physical layout selection in `config/corne.keymap` for DYA/ZMK Studio layout support

## Build

Push changes to `config/**`, `build.yaml`, or the workflow file, then download artifacts from GitHub Actions.

## Notes

- DYA Studio support depends on the `cormoran` ZMK fork + DYA modules declared in `config/west.yml`.
- If you use a 5-column Corne layout, switch the commented `zmk,physical-layout` line in `config/corne.keymap`.
