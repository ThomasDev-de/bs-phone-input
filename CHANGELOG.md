# Changelog

## 1.1.0 (2026-12-09)

### Added

- Support Bootstrap 4.6.2 alongside Bootstrap 5, with automatic dropdown markup selection. Both `data-toggle="phone"` and `data-bs-toggle="phone"` initialize the plugin.
- Populate the country selector from the bundled numbering plans, including previously missing regions.

### Fixed

- Preserve the calling code of international numbers when their country is outside the configured selector.
- Validate the full input, reject extensions, and allow `bsPhone('val', '')` to clear the field.
- Restore the initial number and country on form reset. Preserve label associations, disabled and read-only states, and external form associations.
- Improve country search and keyboard navigation in both Bootstrap versions.

### Security and privacy

- Build country labels using DOM nodes and text instead of HTML strings.
- Load flag images without sending the referring page URL.

## 1.0.1 (2026-10-28)

- Added Bootstrap validation classes and updated the validation documentation.

## 1.0.0 (2026-10-27)

- First tagged release. The phone field receives focus after a country is selected.
