# Changelog

## [Unreleased]

### Changed

- Dimmed the core surfaces of both 2026 themes in a hierarchy —
  **editor (most dimmed) → terminal → panel**:
  - **Dark 2026:** editor `#121314→#0B0C0D`, terminal `#191A1B→#101112`,
    panel `#191A1B→#141516`.
  - **Light 2026:** editor `#FFFFFF→#ECECEE`, terminal `→#F1F1F3` (key added),
    panel `#FAFAFD→#F6F6F8`.
  - Editor-group surfaces (gutter, sticky scroll, breadcrumb, active/hover tab)
    track the editor background for a cohesive look.

## [0.0.1] - 2026

### Added

- Initial release.
- Bundled the official **Dark 2026** and **Light 2026** color themes from the
  built-in VS Code `theme-defaults` extension, including their full `include`
  base-theme chains (`*_modern`, `*_plus`, `*_vs`) so the extension is
  self-contained.
