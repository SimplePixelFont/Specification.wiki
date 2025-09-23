# Data Types 

# Primitive Types
The following lists the data types used within the SimplePixelFont Binary Representation.
| Type | Size | Description | Rust Representaion |
| ---- | ---- | ----------- | ------------------ |
| `UINT8` | 1 byte | A unsigned integer of value 0-255. | `u8`
| `STRING` | NULL TERMINATED | A collection of valid utf8 codepoints followed by a null (\0) byte. | `String` |
| `TABLE_INDEX`
| `RECORD_INDEX`

# Composite Types

| Type | Size | Description | Rust Representaion |
| ---- | ---- | ----------- | ------------------ |
| `ARRAY{UINT8}` | N + 1 | A sized vector, the first byte is of type `UINT8`, and represents the amount of bytes in the vector. Each byte is a item. | `Vec<u8>`