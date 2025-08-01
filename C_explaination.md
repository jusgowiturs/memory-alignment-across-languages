In the following piece of code, the size of structure `a` and `b` are different. The size of struture `a` is `12 ` byte, whereas structure `b` is 8 byte. (Assume each memory is assigned with word length of 4 byte)
```c
#include <stdio.h>
// Struct a
struct a{
    char a; //  1 byte
    int b;  //  4 byte
    char c; //  1 byte
}StrA;
struct b{
    char a,b;   //  1 byte for each variables
    int c;      //  4 byte
    
}StrB;
int main()
{
    printf("\nSize of A structure = %d",sizeof(StrA));
    printf("\nSize of B structure = %d",sizeof(StrB));
    

    return 0;
}
```
---
-   Reason
    -   In `structure a` , char `a` tooks 1 byte , int b tooks 4 byte., Hence char `a` also padded with 4 byte where 3 bytes are unused. Hence 4 + 4 + 4 = 12 byte
    -   In `structure b` char `a` and then char `b` each tooks 1 bytes in the padded 4 byte. Hence 4 (char a,b) + 4 (int) = 8 byte
---