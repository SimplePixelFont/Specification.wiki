# Table Architecture

SimplePixelFont uses tables to structure each component of your font in a expressive and modular fashion. A table defines properties for a certain aspect of your font and consists of 5 sections; `identifiers`, `modifiers`, `configurations`, `links`, and `records`. In particular here is a chart sharing definitions about what each section is for:

| Section | Structure |
| ------- | ----- |
| `Identifier` | This is a single byte which is used by the parser to recognize how to parse the table's data.
| `Modifiers` | This is a single byte which behaves as a series of bit flags, each bit if true alters the data stored in the `Records` section.
| `Configurations` | The first byte behaves as a series of bit flags, each bit if true allows a configuration value to be supplied after the first byte. Configurations are often used to supply values to each `Record`. The order of the supplied configuration values is based on each flag enabled starting from the rightmost bit and skipping values for any flag not enabled. |
| `Links` | Similarly, the first byte is a flag byte, each bit if true allows you to specify a set of table links after the byte. Each set of table links uses the first byte to specify the length of the next array of links, and afterwards each byte represents the index of the table which is being linked. Refer to `ARRAY{T}`.
| `Records` | This is the main data section of a table, it contains indexed sets of data referred to as records. The table type defines the structure which will be used by the records. |
