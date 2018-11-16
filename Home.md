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
MCPY: memcpy
```

透過這些高階指令， c4 就不需要自行處理《記憶體、輸出入、檔案》等事項，而是將這些工作轉交 C 語言函式庫來處理。

