## Simple procedure without including nested or recursive procedures:

In simple procedures we make a call to a function and return to the origin point after execution of that function. The function body doesn't include any further function calls.

Let us consider an example for better understanding of how compilation of a simple procedure works in RISC-V architecture.

The original C code procedure is given below:
```c
long long int simple_procedure (long long int a, long long int b, long long int c, long long int d)
{
long long int f;
f = (a + b) −(c + d);
return f;
}
```

