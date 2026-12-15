# Changelog

Write the changes of the next release under `## [Unreleased]`. `task release VERSION=vX.Y.Z`
puts them into the git tag and the GitHub release, then empties the section again.

## [Unreleased]
- Added: `data-hui-persistent` marks an element of the app that stays usable while a `Modal`
  is open. It is not made `inert`, and neither a click into it nor a drag out of it closes an
  overlay.
