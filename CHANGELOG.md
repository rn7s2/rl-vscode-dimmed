# Changelog

## [Unreleased]

### Changed

- Renamed the themes to **Dimmed Dark 2026** and **Dimmed Light 2026** (ids,
  labels and theme `name` fields) so they are distinct from VS Code's built-in
  2026 themes in the picker.
- Dimmed the core surfaces of both 2026 themes in a hierarchy —
  **editor (most dimmed) → terminal → panel** — using **warm** tints
  (amber-toned darks, cream-toned lights; R > G > B) instead of neutral greys:
  - **Dimmed Dark 2026:** editor `#121314→#100D0A`, terminal `#191A1B→#15110C`,
    panel `#191A1B→#1A150F`.
  - **Dimmed Light 2026:** editor `#FFFFFF→#F0EAE1`, terminal `→#F4EFE7`
    (key added), panel `#FAFAFD→#F8F4ED`.
  - Editor-group surfaces (gutter, sticky scroll, breadcrumb, active/hover tab)
    track the editor background for a cohesive look.

## [0.0.1] - 2026

### Added

- Initial release.
- Bundled the official **Dark 2026** and **Light 2026** color themes from the
  built-in VS Code `theme-defaults` extension, including their full `include`
  base-theme chains (`*_modern`, `*_plus`, `*_vs`) so the extension is
  self-contained.
