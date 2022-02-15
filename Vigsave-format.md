this page docuemnts the `.vigsave` file format that is used to store your saves

## format

### datatypes

- byte array
- byte
- int

`:` is used as a separator between data

all values are LITTLE ENDIAN (least significant bytes last)

a byte is an 8-bit unsigned integer

an int is a 32-bit unsigned integer

### byte array

length prefixed array of bytes. the prefix is 4 bytes long (or a normal int)

example: `:(0x00, 0x00, 0x00, 0x01)(0x05)` yields a byte array of length 1 with value 5 at index 0

### byte

just a single byte

example: `:(0x01)` gives value 1

### int

unsigned 32-bit integer

example: `:(0x00,0x00,0x00,0x05)` gives u32(5)

## implementations

check the util/vigsave folder in the main repo