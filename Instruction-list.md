int math operations = (+=, -=, *=, /=, %=, |=, &=, +, -, *, /, %, |, &, !)

float math operations = (+=, -=, *=, /=, +, -, *, /, !)

each type = (u64, 64, double, u32, 32, float, u16, 16, u8, 8)

***

This is human-readable instruction list
+ 0 - no operation
+ 1 - goto
+ 2 - if
+ 3 - if-else
+ 4 - unless/else
+ 5 - save IP to RAM
+ 6 - set SP from RAM
+ 7 - set SP from arg 1
+ 8 - save SP to RAM
+ 9 - set DP from RAM
+ 10 - set DP from arg 1
+ 11 - save DP to RAM
+ 12 - power off (halt)
+ 13-27 - all uint64_t math operations 
+ 28-42 - all int64_t math operations
+ 43-51 - all double math operations
+ 52-66 - all uint32_t math operations
+ 67-81 - all int32_t math operations
+ 82-90 - all float math operations
+ 91-105 - all uint16_t math operations
+ 106-120 - all int16_t math operations
+ 121-135 - all uint8_t math operations
+ 136-150 - all int8_t math operations
+ 151-160 - operation == for each type 
+ 161-170 - operation != for each type
+ 171-180 - operation > for each type
+ 181-190 - operation < for each type
+ 191-200 - operation >= for each type
+ 201-210 - operation <= for each type
+ 211-220 - increment (++) for each type
+ 221-230 - decrement (--) for each type
+ 231-240 - set const (a = const) for each type
+ 241-250 - set var (a = ram[const]) for each type
+ 251-260 - set from pointer (a = ram[ram[const]]) for each type
+ 261-270 - set var to const (ram[a] = const2) for each type
+ 271-280 - set var to var (ram[a] = ram[const2]) for each type
+ 281-290 - set var to pointer value (ram[a] = ram[ram[const]]) for each type
+ 291-380 - casts each type from each type
+ 381 - I***O*** command write - write data to device's buffer
+ 382 - I***O*** command out - force device to write out data from buffer
+ 383 - ***I***O command read - read data from device's buffer
+ 384 - ***I***O command wait - wait for device (input/end operation/delay)