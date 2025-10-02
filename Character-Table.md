# Character Table

`CharacterTable`s are used to define mappings between pixmaps and utf8-valid grapheme clusters. Additionally, they may contain extra rendering information for each character.

# Modifier Flags
The following is a visual overview of the modifier flags byte. Followed by a table explaining each flag in-depth.
| Bit Index | 0 | 1 | 2..7 |
| ------- | ----- | ---- | -- |
| **Name** | `use_advance_x` |`use_pixmap_index` | reserved |

| Name | Description |
| ---- | ----------- |
| `use_advance_x` | If set to 1, then each character record must supply an extra byte representing the amount of pixels to shift right after drawing the pixmap. This value overwrites the default shift amount which is the pixmap's width. Note that letter spacing is additive to the shift value.
| `use_pixmap_index` | If set to 1, then each character record must supply an extra byte representing the index of the pixmap record within the Pixmap Table(s) linked. This overwrites the default pixmap index which is always the same index as the character record index.

# Configuration Flags
| Bit Index | 0 | 1..7 |
| ------- | ----- | ---- |
| |`constant_cluster_codepoints` | reserved |
| Name | Type | Description |
| ---- | ---- | ----------- |
| `constant_cluster_codepoints` | UINT8 | If set to 1, then each `Character` record `grapheme_cluster` field must have the supplied amount of bytes. |

# Configuration Values
| Name | Description |

# Example
The following byte sequence would define a valid `CharacterTable`. Remember SPF uses little endian encoding so index 0 of a byte sequence would be the rightmost bit.
|    Byte(s)    | Context |
| ---------- | ------- |
| `00000001` | TableIdentifer byte | 
| `00000011` | Modifier Flags Byte, enabling both `use_advance_x` and `use_pixmap_index`. |
| `00000001` | Configuration Flags Byte, enabling `constant_cluster_codepoints` |
| `00000001` | `constant_cluster_codepoints` Value Byte, which is of value 1 given `UINT8` type. |
| `00000001` | Table Links Byte, allowing `PixmapTable`'s to be linked. |
| `00000001`, `00000000` | `PixmapTable` links `Array`, the first byte is of value 1, followed by 0 given `UINT8` type. |
| `00001000`, `00000000`, 