本プロジェクトでは ncursesを利用していますが、`valgrind` を用いたリークチェックにおいて、リークが発生します。
これに関しての議論をまとめたものです。

---

# サンプルコード
```c
#include <ncurses.h>

int main() {
    initscr();
    endwin();
}
```

```sh
$ cc main.c -lncurses
$ valgrind --leak-check=full ./a.out 
==2993998== Memcheck, a memory error detector
==2993998== Copyright (C) 2002-2017, and GNU GPL'd, by Julian Seward et al.
==2993998== Using Valgrind-3.18.1 and LibVEX; rerun with -h for copyright info
==2993998== Command: ./a.out
==2993998== 
==2993998== 
==2993998== HEAP SUMMARY:
==2993998==     in use at exit: 62,794 bytes in 110 blocks
==2993998==   total heap usage: 121 allocs, 11 frees, 71,801 bytes allocated
==2993998== 
==2993998== 9 bytes in 1 blocks are possibly lost in loss record 8 of 68
==2993998==    at 0x4848899: malloc (in /usr/libexec/valgrind/vgpreload_memcheck-amd64-linux.so)
==2993998==    by 0x497458E: strdup (strdup.c:42)
==2993998==    by 0x48ADD54: ??? (in /usr/lib/x86_64-linux-gnu/libtinfo.so.6.3)
==2993998==    by 0x48B1098: _nc_tiparm (in /usr/lib/x86_64-linux-gnu/libtinfo.so.6.3)
==2993998==    by 0x4881238: newterm_sp (in /usr/lib/x86_64-linux-gnu/libncurses.so.6.3)
==2993998==    by 0x4881B4C: newterm (in /usr/lib/x86_64-linux-gnu/libncurses.so.6.3)
==2993998==    by 0x4881BDF: initscr (in /usr/lib/x86_64-linux-gnu/libncurses.so.6.3)
==2993998==    by 0x401148: main (in /home/saraki/Repo/2048/example/ncurses_exit/a.out)
==2993998== 
==2993998== 24 bytes in 1 blocks are possibly lost in loss record 27 of 68
==2993998==    at 0x4848899: malloc (in /usr/libexec/valgrind/vgpreload_memcheck-amd64-linux.so)
==2993998==    by 0x49EC00E: tsearch (tsearch.c:337)
==2993998==    by 0x48ADD6E: ??? (in /usr/lib/x86_64-linux-gnu/libtinfo.so.6.3)
==2993998==    by 0x48B1098: _nc_tiparm (in /usr/lib/x86_64-linux-gnu/libtinfo.so.6.3)
==2993998==    by 0x4881238: newterm_sp (in /usr/lib/x86_64-linux-gnu/libncurses.so.6.3)
==2993998==    by 0x4881B4C: newterm (in /usr/lib/x86_64-linux-gnu/libncurses.so.6.3)
==2993998==    by 0x4881BDF: initscr (in /usr/lib/x86_64-linux-gnu/libncurses.so.6.3)
==2993998==    by 0x401148: main (in /home/saraki/Repo/2048/example/ncurses_exit/a.out)
==2993998== 
==2993998== 168 bytes in 1 blocks are possibly lost in loss record 52 of 68
==2993998==    at 0x484DA83: calloc (in /usr/libexec/valgrind/vgpreload_memcheck-amd64-linux.so)
==2993998==    by 0x48ADCCD: ??? (in /usr/lib/x86_64-linux-gnu/libtinfo.so.6.3)
==2993998==    by 0x48B1098: _nc_tiparm (in /usr/lib/x86_64-linux-gnu/libtinfo.so.6.3)
==2993998==    by 0x4881238: newterm_sp (in /usr/lib/x86_64-linux-gnu/libncurses.so.6.3)
==2993998==    by 0x4881B4C: newterm (in /usr/lib/x86_64-linux-gnu/libncurses.so.6.3)
==2993998==    by 0x4881BDF: initscr (in /usr/lib/x86_64-linux-gnu/libncurses.so.6.3)
==2993998==    by 0x401148: main (in /home/saraki/Repo/2048/example/ncurses_exit/a.out)
==2993998== 
==2993998== LEAK SUMMARY:
==2993998==    definitely lost: 0 bytes in 0 blocks
==2993998==    indirectly lost: 0 bytes in 0 blocks
==2993998==      possibly lost: 201 bytes in 3 blocks
==2993998==    still reachable: 62,593 bytes in 107 blocks
==2993998==         suppressed: 0 bytes in 0 blocks
==2993998== Reachable blocks (those to which a pointer was found) are not shown.
==2993998== To see them, rerun with: --leak-check=full --show-leak-kinds=all
==2993998== 
==2993998== For lists of detected and suppressed errors, rerun with: -s
==2993998== ERROR SUMMARY: 3 errors from 3 contexts (suppressed: 0 from 0)
```

きちんと終了処理である、`endwin();`を使用してもリークが出るのには以下の理由があります。

> Any implementation of curses must not free the memory associated with a screen, since (even after calling endwin), it must be available for use in the next call to refresh. There are also chunks of memory held for performance reasons. That makes it hard to analyze curses applications for memory leaks. To work around this, one can build a debugging version of the ncurses library which frees those chunks which it can, and provides these functions to free all of the memory allocated by the ncurses library.
- 出典: [_nc_free_and_exit(3) - Linux man page](https://linux.die.net/man/3/_nc_free_and_exit)

