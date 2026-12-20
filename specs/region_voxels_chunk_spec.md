# Voxels Chunk (version 2)

IDs and states are separated for extRLE16 compression efficiency.

File format BNF (RFC 5234):

```bnf
chunk    = (65536*uint16)  block ids
           (65536*uint16)  block states

uint16   = 2byte           16 bit little-endian unsigned integer
byte     = %x00-FF         8 bit unsigned integer
```

65536 is the number of voxels in the surface batch of one column (16 × 256 × 16). It covers section indices 0 through 15.

## Block state

Block state is encoded in 16 bits:
- 0-2 bits (3) - block rotation index
- 3-5 bits (3) - segment block bits
- 6-7 bits (2) - reserved
- 8-15 bits (8) - user bits


## Vertical sections (layer `sections`, payload version 1)

A layer entry belongs to the same X,Z column as its surface batch. It starts with little-endian i32 version 1. Read records up to the end of the entry. Each record contains the following fields in order.

1. Signed little-endian i32 section index `sy`. Each index occurs once and lies outside 0…15. The first world Y is `16 * sy`.
2. Runs of consecutive equal voxels until exactly 4096 cells have been decoded. The local index is `(y * 16 + z) * 16 + x`.
3. Little-endian i32 metadata byte length followed by a serialized block metadata heap with section-local indices.

A run starts with a positive little-endian u16 length and a little-endian u16 palette index. The palette starts empty for each section. If the index equals the number of entries, read a little-endian i32 UTF-8 byte count followed by the block name, and append the name. Larger indices are invalid. The run ends with the packed little-endian u16 block state.

Edited sections, generation placements and eager surface extensions are persisted. Other sections are regenerated on demand. Lighting for extra sections is rebuilt on load.

## Script transfer

Column packet flag `0x04` indicates an appended sections payload followed by its little-endian i32 length, excluding the length field. The surface packet remains first. A version-only payload clears existing extra sections. A live export includes transient sections as well.
