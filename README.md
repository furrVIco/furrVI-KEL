# furrVI-KEL

Kelvaroq build used by the [FurrVI launcher](https://github.com/furrVIco/furrVI-launcher) as the **KELVAROK** card.

Releases on this repository are consumed by the launcher's KELVAROK card: it downloads the package zip, finds
`bin\native\kelvaroq-engine.exe`, and starts the game through that engine with the settings from the Graphics page
(never through Kelvaroq's own GUI launcher).

The launcher picks the first release asset whose name ends in `.zip` and does not contain `source`. The release tag
is the version the card shows (`v0.3.1-test.46` → `0.3.1-test.46`).

Do not put `source` in the package asset name.

This repository is published by furrVIco; Kelvaroq is made by the Kelvaroq contributors.
