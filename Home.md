## Simple procedure without including nested or recursive procedures:

In simple procedures we make a call to a function and return to the origin point after execution of that function. The function body doesn't include any further function calls.
Let us consider an example for better understanding of how compilation of a simple procedure works in RISC-V architecture.

### The original C code procedure is given below:
```c
long long int simple_procedure (long long int a, long long int b, long long int c)
{
long long int f;
f = (a + b) −(c * 8);
return f;
}
```
Above code represents a function definition in C with return type long long int which is a signed datatype of 64 bit(8 bytes) wide. It performs arithmetic operation on 4 variables which are all of long long int too.
 
### Compiled RISC-V assembly code:
```assembly
simple_procedure:
addi sp, sp, -24  //-----> provide 3 stack rooms 
sd x5, 16(sp)     //-----> store value of x5 at (stack pointer + 16)th location
sd x6, 8(sp)      //-----> store value of x6 at (stack pointer + 8)th location
sd x20, 0(sp)     //-----> store value of x20 at (stack pointer + 0)th location
add x5, x10, x11  //-----> register x5 contains a + b
slli x6, x12, 3  //-----> register x6 contains c * 8
sub x20, x5, x6   //-----> f = x5 − x6, which is (a + b)−(c * d)
addi x10, x20, 0  //-----> returns f (x10 = x20 + 0)
ld x20, 0(sp)     //-----> restore register x20 for caller
ld x6, 8(sp)      //-----> restore register x6 for caller
ld x5, 16(sp)     //-----> restore register x5 for caller
addi sp, sp, 24   //-----> adjust stack to delete 3 items
jalr x0, 0(x1)    //-----> branch back to calling routine
```
Initially the procedure is called by the caller by jump and link instruction to "simple_procedure". i.e., 
```assembly
jal simple_procedure
```
On doing so the PC jumps to callee after storing PC + 4 in return address register x1.  
Next step is to store/push the old values of x5, x6 and x20 registers into stack. The stack pointer register(sp) contains the highest location preset. Subtracting value from the stack pointer results in expansion of stack and adding value shrinks the stack.
For pushing values to stack we need to follow below steps:
1. We first need to subtract the value from sp register to create rooms in stack(stack expansion). In the above example we need to create 3 rooms for 3 doublewords, this value is computed as (16 x 3) i.e., (doubleword x 3) = 24
2. We then store values at stack locations in the order of higher memory location to lower memory location. This is done by providing right offset values in store doubleword instruction.

<p align="center"> <img src="https://github.com/RakshithaRShettigar/RISC-V/assets/109401667/aa1c7cd8-1776-4460-9746-bb6802372d43" width="60%" height="60%">

In tha above diagram we have considered an example where sp register has value preset to 64'h28 and thus it points to corresponding memory address 64'h28.

<p align="center"> <img src="https://github.com/RakshithaRShettigar/RISC-V/assets/109401667/0d04e3ab-99b8-401a-97d1-e4a10a0ffe1a" width = "60%" height = "60%">


In the above diagram we have allocate 3 doubleword room stack by subtarcting 24. Thus now sp points to 64'h10 and the values from x5, x6 and x20 are pushed to 64'h10, 64'h18 and 64'h20.

This procedure is done due to the concept of saving and restoring old values of registers.
As per the register convention:
* x5−x7 and x28−x31: temporary registers that are not preserved by the callee (called procedure) on a procedure call
* x8−x9 and x18−x27: saved registers that must be preserved on a procedure call (if used, the callee saves and restores them)
In the above example we use register x5, x6 and x20. x5 and x6 are temporary registers and need not be preserved. Hence we can drop the 2 store and 2 load instructions corresponding to x5 and x6. However storing and loading x20 is necessary.

Thus above code can be rewritten as:
```assembly
simple_procedure:
addi sp, sp, -24  //-----> provide 3 stack rooms 
sd x20, 0(sp)     //-----> store value of x20 at (stack pointer + 0)th location
add x5, x10, x11  //-----> register x5 contains a + b
slli x6, x12, 3  //-----> register x6 contains c * 8
sub x20, x5, x6   //-----> f = x5 − x6, which is (a + b)−(c * d)
addi x10, x20, 0  //-----> returns f (x10 = x20 + 0)
ld x20, 0(sp)     //-----> restore register x20 for caller
addi sp, sp, 24   //-----> adjust stack to delete 3 items
jalr x0, 0(x1)    //-----> branch back to calling routine
```
--------------------------------------------------------------------------------------------------------------------------------------------------
### Stack in MIPS
In MIPS ISA, the procedure abstraction for a simple procedure is same as that of RISC-V, however we can notice certain changes interms of stack push and pop.
In MIPS, we do not initially allocate stack rooms by subtracting stack pointer, instead we move the stack pointer one location above as we push value to the stack by subtracting 4(as MIPS is 32 bit architecture) from stack pointer.<br>
The push and pop operations in MIPS is given as:<br>
```
Push : addi $sp, $sp, -4
       sw $ra, 0($sp)
Pop  : lw $ra, 0($sp)
       addi $sp, $sp, 4
```
-------------------------------------------------------------------------------------------------------
After storing x20 in stack, we need to perform (a + b). a and b are parameters to the procedure and they must be passed through parameter registers ranging from x10 to x17. Here we have considered a to be present in x10 and b to be present in x11. The result of addition is stored in x5. We need to then perform (c x 8). c is represented by x12. To multipy by 8 we can perform shift left by 3 times and store the result in x6. Finally we perform addition of the 2 results and store final result in x20.<br>
After computation is done, we move the value of x20 to x10. x10 represents return value register.<br>
We then restore the value of x20 register using load/pop from stack instruction.<br>
Finally we jump back to the origin point using return address register, x1.
