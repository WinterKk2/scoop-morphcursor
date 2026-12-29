# MorphCursor Scoop Bucket

This is the community bucket for MorphCursor, an animated Windows cursor.

## Install

~~~powershell
scoop bucket add morphcursor https://github.com/WinterKk2/scoop-morphcursor
scoop install morphcursor
~~~

Only stable GitHub Releases are synchronized. Preview builds are not selected.

MorphCursor has its own installer, tray process, UIAccess helper, optional system cursor theme, and automatic updater. The manifest intentionally installs the portable release archive and creates a shortcut. Exit MorphCursor before changing or removing the Scoop package. Use the in-app installer for UIAccess or system cursor theme integration.

## Maintainer notes

The workflow checks the latest non-draft, non-prerelease MorphCursor release, downloads the sidecar SHA-256 file, verifies the archive digest, and commits the manifest only when the version or hash changes. It runs on a schedule and can also be started with workflow_dispatch.
