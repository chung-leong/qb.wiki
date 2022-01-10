unpack_be - Unpack a big-endian number

`number unpack_be(uint8[] $bytes[, uint32 $offset[, uint32 $type]])`

unpack_be() unpacks a big-endian integer or floating point stored in a byte array. 

### Parameters:
> ***bytes*** - The byte array containing the number.

> ***offset*** - The byte offset to start reading from. If omitted, it's assumed to be zero.

> ***type*** - A constant indicating the type. It can be _int8_, _int16_, _int32_, _int64_, _uint8_, _uint16_, _uint32_, _uint64_, _float32_, or _float64_. If omitted, the compiler will determine the type from the context (i.e. from the variable to which the return value is assigned).

### Return Value:
A unpacked number. 

### Version
1.0 and above.
