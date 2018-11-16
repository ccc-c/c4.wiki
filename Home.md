# 簡介 -- C4 編譯器 

[C4 編譯器](https://github.com/rswier/c4) 是 [rswier](https://github.com/rswier/) 寫的一個小型 C 語言編譯器，整個編譯器只有 527 行，而且可以進行《自我編譯》 (用 c4 編譯 c4.c 原始碼)。

c4 編譯完成後，會立刻執行編譯出來的機器碼 (中介虛擬機)，該機器碼包含以下高階指令 (透過呼叫 C 語言函數完成) :

```
OPEN: open
READ: read
CLOS: close, 
PRTF: printf
MALC: malloc
FREE: free
MSET: memset
MCMP: memcmp
```

透過這些高階指令， c4 就不需要自行處理《記憶體、輸出入、檔案》等事項，而是將這些工作轉交 C 語言函式庫來處理。

C4 的虛擬機是一種堆疊機，包含累積器 a, 堆疊暫存器 sp, 框架暫存器 bp 。其中所有 +-*/ 等運算幾乎都是對 a 進行的，而 bp 則可被用來存取區域變數。

該堆疊機除了上述的高階指令外，還包含以下機器指令：

```
LEA : load local address 載入區域變數
IMM : load global address or immediate 載入全域變數或立即值
JMP : jump               躍躍指令
JSR : jump to subroutine 跳到副程式
BZ  : branch if zero     if (a==0) goto m[pc]
BNZ : branch if not zero if (a!=0) goto m[pc]
ENT : enter subroutine   進入副程式
ADJ : stack adjust       調整堆疊
LEV : leave subroutine   離開副程式
LI  : load int           載入整數
LC  : load char          載入字元
SI  : store int          儲存整數
SC  : store char         儲存字元
PSH : push               推入堆疊
OR  : a = a OR pop       pop 代表從堆疊中取出一個元素
XOR : a = a XOR pop
AND : a = a AND pop
EQ : a = a EQ pop
NE : a = a NE pop
LT : a = a LT pop
GT : a = a GT pop
LE : a = a LE pop
GE : a = a GE pop
SHL : a = a SHL pop
SHR : a = a SHR pop
ADD : a = a ADD pop
SUB : a = a SUB pop
MUL : a = a MUL pop
DIV : a = a DIV pop
MOD : a = a MOD pop
EXIT : 終止離開
```




