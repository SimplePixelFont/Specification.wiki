# Data Types
The following lists the data types used within the SimplePixelFont Binary Representation.
# Primitive Types
| Type | Size | Description | Rust Representaion |
| ---- | ---- | ----------- | ------------------ |
| `bol` | 1 bit | A single true/false flag bit | `bool` |
| `u8` | 1 byte | A unsigned integer of value 0-255. | `u8`
| `str` | Null Terminated | A collection of valid utf8 codepoints followed by a null (\0) byte. | `String` |
| `None` | 0 bytes | A value of nothing. Ignored by the serializer. | `None` |

# Generic Types
| Type | Size | Description | Rust Representaion |
| ---- | ---- | ----------- | ------------------ |
| `Tuple<T>` | sizeof(T) + 1 | A sized vector, the first byte is of type `u8`, and represents the amount of items in the vector. The total size in bytes of the tuple is `sizeof(T) * N` | `Vec<T>`
| `Index<T>` | 1 byte | A single `u8` byte representing the index of a record within its parent table | `u8` |
| `Range<u8, u8>` | 1 byte | A number delimited by 2 `u8`s, inclusively. | `u8`
| `Union<T, U>` | `sizeof(T) or sizeof(U)` | A constant value of either type `T` or `U` | `Option<T>` |