# Changelog

## [0.0.2]

### Changed

- **Dimmed Light 2026**: made the editor active-line background clearly
  visible but soft (`editor.lineHighlightBackground` → `#E2DACA`; previously
  `#E6E0D540`, which was nearly invisible against the editor background), and
  made the vertical rulers legible (`editorRuler.foreground` → `#C7BDA7`;
  previously `#F3EFE6`, which was lighter than the background and effectively
  hidden).

## [Unreleased]

### Removed

- Dropped the **Dimmed Dark 2026** theme and its base files
  (`2026-dark.json`, `dark_modern.json`, `dark_plus.json`, `dark_vs.json`).
  The base Dark 2026 is already very dark, so the warm dim was barely
  perceptible; this extension now focuses solely on the light variant.

### Changed

- Renamed the themes to **Dimmed Dark 2026** and **Dimmed Light 2026** (ids,
  labels and theme `name` fields) so they are distinct from VS Code's built-in
  2026 themes in the picker.
- Re-toned the **entire** UI surface/border palette to a cohesive **warm**
  ramp (R > G > B) instead of dimming only a few surfaces. The base theme's
  small steps between adjacent elements are preserved, so nothing clashes —
  the whole window is gently, globally dimmed with the editor as the deepest
  point. (Inspired by iredchuk/light-plus-dimmed's smooth, global approach.)
  - **Dimmed Dark 2026** ramp: editor `#100D0A` → terminal `#15110C` →
    chrome (sidebar/activity/status/title/tabs/inputs) `#17130E` →
    panel `#1A150F` → menus & widgets `#1D1812`; borders warmed to `#251F19`.
  - **Dimmed Light 2026** ramp: editor `#EFE9DF` → terminal `#F2EDE4` →
    panel `#F5F0E7` → chrome `#F6F2EA` → inputs/dropdowns `#FBF8F2`;
    borders warmed to `#EAE6DC`.
  - Editor-group surfaces (gutter, sticky scroll, breadcrumb, active/hover tab)
    track the editor background for a cohesive look.
  - Accents, syntax token colors and foreground text are left unchanged.

## [0.0.1] - 2026

### Added

- Initial release.
- Bundled the official **Dark 2026** and **Light 2026** color themes from the
  built-in VS Code `theme-defaults` extension, including their full `include`
  base-theme chains (`*_modern`, `*_plus`, `*_vs`) so the extension is
  self-contained.
