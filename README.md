# Better Slavic: Free Nations

Europa Universalis IV addon that starts the 1444 game with three extra independent Slavic and Carpathian countries:

- **Slovakia**: Pozsony, Trencin, Hont, Spis and Zemplen, taken from Hungary.
- **Transylvania**: Hunyad, Bihar, Temes, Maros, Turda, Kiralyfold and Maramaros, taken from Hungary.
- **Bulgaria**: Tarnovo, Tirnovo, Vidin, Nis, Plovdiv, Silistria, Burgas and Tolcu, taken from the Ottomans.

Hungary and the Ottomans lose their cores on these provinces at the start, so taking them back is a real war rather than a free reconquest.

Later bookmarks follow history: the Ottomans annex Bulgaria in 1447, Hungary takes Slovakia in 1460 and Transylvania in 1465. After that the provinces carry the vanilla history (Habsburg occupation, the 1526 split and so on).

Requires **Better Slavic** (the core mod). Built for EU4 1.37.5.

## Install

Not on the Steam Workshop. Copy the folder to `.../Europa Universalis IV/mod/bsmore`, add a `bsmore.mod` with the contents of `descriptor.mod` plus a `path="..."` line, and enable it in the launcher together with Better Slavic.

## Compatibility

Replaces the vanilla history files of the 20 provinces listed above (`history/provinces/`). Mods that change the 1444 owners in Hungary or the Balkans will conflict.

When updating to a new patch, rebuild these files from the new vanilla ones: change the starting owner and controller, drop the Hungarian or Ottoman starting core, remove pre-1444 entries that hand the province back to them, and re-add the annexation date.
