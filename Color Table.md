Stores RGBA color values that can be referenced by pixmap data.

## Use Cases

- **Pixmap palettes** - When linked to a Pixmap Table, provides the color palette for indexed pixel data.
- **Color storage** - Can store color sets independently for other purposes.

## Table Structure

### Identifier
- **Value**: `0x03`


## Modifier Flags

| Bit | Name | Description |
| --- | ---- | ----------- |
| 0 | `use_color_type` |  |
| 1-7 | — | Reserved for future use. |

### Flag Details

- **`use_color_type`**: # use_color_type details

Write the documentation content for use_color_type details here.

## Configuration Flags

| Bit | Name | Description |
| --- | ---- | ----------- |
| 0 | `use_constant_alpha` |  |
| 1-7 | — | Reserved for future use. |

### Configuration Values

| Name | Type | Condition | Description |
| ---- | ---- | --------- | ----------- |
| `constant_alpha` | `u8` |  |  |

## Record Fields


Each record contains the following fields in order:

| Field | Type | Condition | Description |
| ----- | ---- | --------- | ----------- |
| `color_type` | `[TYPE_PLACEHOLDER]` | # color_type

Write the documentation content for color_type here. | # color_type

Write the documentation content for color_type here. |
| `alpha` | `[TYPE_PLACEHOLDER]` | # alpha

Write the documentation content for alpha here. | # alpha

Write the documentation content for alpha here. |
| `red` | `[TYPE_PLACEHOLDER]` | # red

Write the documentation content for red here. | # red

Write the documentation content for red here. |
| `green` | `[TYPE_PLACEHOLDER]` | # green

Write the documentation content for green here. | # green

Write the documentation content for green here. |
| `blue` | `[TYPE_PLACEHOLDER]` | # blue

Write the documentation content for blue here. | # blue

Write the documentation content for blue here. |

## Examples


Provide example records demonstrating various field combinations:

**Example 1: Minimal record** (no optional fields)
```
[EXAMPLE_PLACEHOLDER]
```

**Example 2: With optional fields**
```
[EXAMPLE_PLACEHOLDER]
```


## Complete Table Example


The following byte sequence defines a minimal table with example records:

| Byte(s) | Binary | Hex | Description |
| ------- | ------ | --- | ----------- |
| 1 | `[BINARY_PLACEHOLDER]` | `[HEX_PLACEHOLDER]` | Table identifier |
| ... | ... | ... | [DESCRIPTION_PLACEHOLDER] |
