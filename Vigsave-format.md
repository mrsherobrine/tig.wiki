this page docuemnts the `.vigsave` file format that is used to store your saves

## format


### datatypes

- byte
- byte array
- int
- int array

`:` is used as a separator between data

all values are BIG ENDIAN (least significant bytes last)

a byte is an 8-bit unsigned integer

an int is a 32-bit unsigned integer

### byte

just a single byte

example: `:(0x01)` gives value 1

### byte array

length prefixed array of bytes. the prefix is an int

example: `:(0x00, 0x00, 0x00, 0x01)(0x05)` yields a byte[1] with value 5 at index 0

### int

unsigned 32-bit integer

example: `:(0x00,0x00,0x00,0x05)` gives u32(5)

### int array

length prefixed array of ints. the prefix is an int.

example: `:(0x00, 0x00, 0x00, 0x001)(0x00, 0x00, 0x00, 0x001)` gives int[1] with value 1 at index 0

## implementations

check the util/vigsave folder in the main repo