# iOS Shortcut Engineering release metadata

This public repository hosts static release descriptors for iOS Shortcut
Engineering products. Each product has one stable JSON feed at
`<product>/release-descriptor.json` (for example,
`prompt-genius/release-descriptor.json`). GitHub Pages serves this branch root.

The Prompt Genius descriptor currently has status `test_only` and a null
installation URL. It verifies public HTTPS JSON retrieval and cannot offer an
install. Release descriptors contain metadata only; this repository does not
host Shortcut files or source code.

For a future approved release, update only the relevant product descriptor.
Use `distribution_status: published` and an authorized Apple Shortcut share
URL only after that release is approved. Keep credentials, source, logs,
artifacts, and unapproved links out of this repository.
