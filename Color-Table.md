# Color Table

Given the Color Table is linked to a Pixmap Table, the Color Table is used for storing colors which are mapped to the pixels of a pixmap. Otherwise, this table can also be used to simply store sets of colors. Colors must follow the RGBA color type, consisting of a red, green, blue, and alpha channel. Due to the structure record values follow, these channel values are supplied in `ARGB` (Alpha channel value is first).

# Modifier Flags

## Visual Overview
| Bit Index | 0..7 |
| ------- | ---- |
| | reserved |

> [!IMPORTANT]
> The `modifier flags` byte must be pushed, regardless of having no meaning within the Table. This is to ensure backwards compatibility, and allow future developments which may add modifiers to the Table.

# Configuration Flags

## Visual Overview
| Bit Index | 0 | 1..7 |
| ------- | ----- | ---- |
| |`constant_alpha` | reserved |

| Name | Type | Description |
| ---- | ---- | ----------- |
| `constant_alpha` | UINT8 | Defines the alpha channel value each `Color` record within this table will have |

# Table Links
## Visual Overview
| Bit Index | 0..7 |
| ------- | ---- |
| | reserved |

> [!IMPORTANT]
> The `table links` byte must be pushed, regardless of having no meaning within the Table. This is to ensure backwards compatibility, and allow future developments which may add `table links` to the Table.

# Record Structure
## Visual Overview
| Byte Index | 0 (optional) | 1 | 2 | 3 |
| ---------- | ------------ | - | - | - |
| |`custom_alpha` | `r` | `g` | `b` |

| Name | Type | Description |
| ---- | ---- | ----------- |
| `constant_alpha` | OPTIONAL{UINT8} | Defines the alpha channel value of the Color record. This must only be supplied if the `constant_alpha` configuration flag is not set. |
| `r` | UINT8 | Defines the red channel value of the Color record.
| `g` | UINT8 | Defines the green channel value of the Color record.
| `b` | UINT8 | Defines the blue channel value of the Color record.