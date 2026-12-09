# PStory Sprites

Sprite assets from PStory (PokéTibia), decoded from the client's 71 `OTZ3` sprite parts into individual PNGs.

Most files are sheets, not single frames. Dimensions are multiples of the 32×32 base tile, so animation sits inside the same image. An outfit at 256×192 is a 4×3 grid of 64×64 cells, and effects are tall strips of stacked frames.

| Folder | Files | Size | Common size |
| --- | --- | --- | --- |
| `itens` | 55,065 | 144 MB | 32×32, 64×64 |
| `effects` | 4,489 | 484 MB | 64×5760, 64×864 |
| `outfits` | 5,673 | 87 MB | 256×256, 256×192 |
| `missiles` | 448 | 5.4 MB | 96×96, 192×192 |

2,664 items, 1,128 outfits and 51 effects were empty and were not included.

Names carry the sprite id from the `.dat`, zero-padded, so they sort the way you'd expect: `item_00100.png`, `outfit_0001.png`, `missile_001.png`.

Folders on GitHub cap at 1,000 files, split by id range (`itens/00000-00999/`, `effects/2000-2999/`). `missiles` stays flat at 448.

Outfits carry two frame groups in the `.dat`: one for standing, one for walking. Each outfit is a single file here, with the standing pose as the **first row** and the walk cycle after it — the layout a client without frame-group support actually plays. Only the first frame of the standing group is kept, it is row 0. The remaining standing frames are an idle animation that only a 10.57+ client can show, so they are not in the sheet.

The PNGs are bare: `IHDR`, `IDAT`, `IEND` and nothing else.

Pokémon and all related names, characters, and assets are trademarks and copyrights of Nintendo, Creatures Inc., GAME FREAK inc., and The Pokémon Company. Engine assets derived from Tibia are property of CipSoft GmbH.
