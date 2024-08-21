### reinterpret
reinterpret is directly modifying and/or manipulate a array of bytes.
```c++
*reinterpret<int*>(data.data()) = 1; // -> 4 byte valued as 1.
```
so while `1` is defined as a byte it is a int inside the memory address.
> PR's must restrain from using **memcpy** as it is C-style practice.