# Changelog

## [Unreleased]
### Added
- labware: 5 device-library records from NOTABLE / NOTABLE-96 Neon (keys = Neon codes; show=false, verified_ablelabs=false)
- pipettes: 8ch/1ch records with public values only (channel, working_volume, flow_rate default/max)
- aliases: new collection mapping reference keys to NOTABLE / NOTABLE-96 Neon codes and product codes (not yet checked by scripts/validate.py)
- aliases: NOTABLE app key (`app_notable`), SUITABLE Neon code (`neon_suitable`) and retired reference keys (`old_keys`); 165 labware whose NOTABLE app key differs only by spaces are now mapped

### Changed
- labware: `pcr-plate` hidden (show=false) until it is measured again (depth is larger than height)
- labware: product names cleaned up (leading spaces removed on 4 records; NEST 402501 name now matches its key)
- aliases: NOTABLE Neon code removed from the Bio-Rad HSP9601 row (`biorad_96_pcr_plate_hsp9601` is in one site configuration only, not in the device default library)

### Removed
- labware: two duplicate BL-6078 records; their keys are kept as `old_keys` of the BL-6078 alias

## [v1.0.0] - 2026-04-29
### Added
- Initial repository structure
- Labware, Modules, Liquid collections with JSON Schema
- Validation script with pre-commit hook
