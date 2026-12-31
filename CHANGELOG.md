# Changelog

## Unreleased

### Security

- Android: Filament (`filament-android`, `filament-utils-android`, `gltfio-android`) goes from
  1.75.0 to 1.82.0, which includes the upstream fixes for out-of-bounds reads and writes when gltfio
  decodes malformed glTF/GLB files: Draco vertex and face indices, sparse accessors and UV slots
  (1.81.0), and accessor sizes that wrap around, joints, skins and morph targets
  (google/filament#10841, first released in 1.81.1). A model loaded by `Scene3D` is parsed in the
  app's process, so a crafted file could crash the app or corrupt its memory. The README now says
  which models to trust, and that KTX2/Basis Universal textures from untrusted sources should be
  avoided until google/filament#10523 is fixed upstream.

## 0.1.1 - 2026-12-08

- Installs with PAM Native 1.x: `pushinbr/pam-native` accepts `^0.8 || ^0.9 || ^0.10 || ^1.0`,
  and the plugin manifest accepts cores below 2.0.0. No code change since 0.1.0.

## 0.1.0 - 2026-08-23

- Initial release for PAM Native 0.8 on PHP 8.5.

