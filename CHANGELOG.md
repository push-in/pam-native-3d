# Changelog

## Unreleased

### Security

- README: models loaded by `Scene3D` are parsed by Filament's gltfio in the app's process, so the
  README now says to load only models you ship or trust and to validate user-supplied models on a
  server first. Filament 1.75.0, used by this release, does not have the upstream fixes for
  malformed glTF/GLB files (1.81.0 and 1.81.1); KTX2/Basis Universal textures from untrusted sources
  should be avoided until google/filament#10523 is fixed. No code change.

## 0.1.1 - 2026-12-08

- Installs with PAM Native 1.x: `pushinbr/pam-native` accepts `^0.8 || ^0.9 || ^0.10 || ^1.0`,
  and the plugin manifest accepts cores below 2.0.0. No code change since 0.1.0.

## 0.1.0 - 2026-08-23

- Initial release for PAM Native 0.8 on PHP 8.5.

