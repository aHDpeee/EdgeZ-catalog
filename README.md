# EdgeZ Catalog — archived compatibility source

The maintained public directory has moved to
[EdgeZ-releases/catalog](https://github.com/aHDpeee/EdgeZ-releases/tree/main/catalog).

Use the [current plugin index](https://github.com/aHDpeee/EdgeZ-releases/blob/main/catalog/index.json),
[recommendations](https://github.com/aHDpeee/EdgeZ-releases/blob/main/catalog/recommendations.json)
and [plugin proposals](https://github.com/aHDpeee/EdgeZ-releases/issues) in that repository.

This repository's existing JSON indexes and release assets are frozen and
retained for older EdgeZ clients. They are not updated. Update EdgeZ to use
the current directory. Existing installations do not automatically transfer
publisher/update-source settings or permissions. No new packages or reports
are accepted here.

---

# EdgeZ Catalog

A unified public metadata directory for EdgeZ. Plugins remain in their publishers' own public GitHub repositories. This repository contains metadata only, not the EdgeZ engine or plugin binaries.

Engine downloads: [EdgeZ releases](https://github.com/aHDpeee/EdgeZ-releases).

## Browse

In a compatible EdgeZ build: Plugins → Add plugins → Browse plugins → Load community directory.

The directory includes thirteen owner-published EdgeZ preview packages. Listings are not signed guarantees of safe code or physical-device certification. Every download still requires exact package and permission review in EdgeZ. Installing a package never follows automatically from listing it here.

## Submit a plugin

Open a plugin submission issue. Include the public source repository, stable release tag, .edgez asset, SHA-256, byte size, package ID and version, minimum compatible engine version code, license, requested permissions, dependencies and test evidence. Explain why each permission is necessary.

Maintainers should verify publisher control of the repository, inspect the source and artifact, confirm license and compatibility, and record review evidence before adding a listing. Never reuse an ID for an unrelated publisher or change the bytes of a published version. Increment the directory revision for every change. Remove compromised or abandoned listings; removal does not remotely uninstall anything.

This directory is unsigned. HTTPS and package hashes do not prove publisher identity. Do not submit private data, signing keys, unpublished source, or user configuration.

## Recommendations & Inspiration

The [recommendations.json](recommendations.json) file contains both the editorial references and the open-source Android recommendations. Edit it and increment its independent `revision` for every byte change. Keep `format` at 1. In EdgeZ, use Settings → About → Recommendations & Inspiration → Refresh catalog. No APK rebuild is needed for subsequent catalog revisions.

The plugin index (`index.json`) and recommendations (`recommendations.json`) are separate schemas and revision streams in this same repository. The recommendations contain no executable code, private inventory or automatic installation instructions. Verify official HTTPS destinations and pinned icon metadata before publication.
