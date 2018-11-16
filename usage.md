# C4 編譯器的使用方式

```
PS D:\ccc\book\c4> gcc c4.c -o c4
PS D:\ccc\book\c4> ./c4 hello.c
hello, world
exit(0) cycle = 9
PS D:\ccc\book\c4> ./c4 sum.c
sum(10)=55
exit(0) cycle = 303
PS D:\ccc\book\c4> ./c4 -s hello.c
1: #include <stdio.h>
2:
3: int main()
4: {
5:   printf("hello, world\n");
    ENT  0
    IMM  8454232
    PSH
    PRTF
    ADJ  1
6:   return 0;
    IMM  0
    LEV
7: }
    LEV
PS D:\ccc\book\c4> ./c4 -s sum.c
1: #include <stdio.h>
2:
3: // sum(n) = 1+2+...+n
4: int sum(int n) {
5:   int s;
6:   int i;
7:   s=0;
    ENT  2
    LEA  -1
    PSH
    IMM  0
    SI
8:   i=1;
    LEA  -2
    PSH
    IMM  1
    SI
9:   while (i <= n) {
    LEA  -2
    LI
    PSH
    LEA  2
    LI
    LE
    BZ   0
10:     s = s + i;
    LEA  -1
    PSH
    LEA  -1
    LI
    PSH
    LEA  -2
    LI
    ADD
    SI
11:     i ++;
    LEA  -2
    PSH
    LI
    PSH
    IMM  1
    ADD
    SI
    PSH
    IMM  1
    SUB
12:   }
13:   return s;
    JMP  11206796
    LEA  -1
    LI
    LEV
14: }
    LEV
15:
16: int main() {
17:   printf("sum(10)=%d\n", sum(10));
    ENT  0
    IMM  11468888
    PSH
    IMM  10
    PSH
    JSR  11206740
    ADJ  1
    PSH
    PRTF
    ADJ  2
18:   return 0;
    IMM  0
    LEV
19: }
    LEV
```