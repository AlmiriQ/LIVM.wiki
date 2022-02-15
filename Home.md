# Welcome to the LIVM wiki!
## Usage
The code below shows how to use LIVM in C code (vmram is uint64_t* variable, here your code & data can be located)
```c
struct VMinst vm = createVM(256); // alloc LIVM with 256 bytes
loadRAM(&vm, vmram, sizeof vmram / sizeof(uint64_t)); // load program (uint64_t*) into LIVM's RAM
runVM(&vm); // start LIVM instance
deleteVM(&vm); // free memory
```
## Chain call (or something else idk)
```c
deleteVM(runVM(loadRAM(createVM(256), vmram, sizeof vmram / sizeof(uint64_t)))); // the same as code above but in 1 line
```
## Instructions and operation codes
```
CODE:
  OPCODE ARGC ARG1 ARG2 ... // any instruction can have 0-8 args
  OPCODE 2 ARG1 ARG2 // 2 args
  OPCODE 1 ARG1 // 1 arg
  OPCODE 0 // no args
```
[human-readable instruction list](https://github.com/AlmiriQ/LIVM/wiki/Instruction-list)