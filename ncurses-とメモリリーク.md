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

---

# このメモリリークにどう対応すべきか

## 結論: 基本的には無視すべき

ncursesライブラリによるメモリリークは、**ほとんどのケースで無視して問題ありません**。理由は以下の通りです:

### 1. 実害がない
- プログラム終了時にOSがすべてのメモリを回収する
- アプリケーション実行中にメモリ使用量が増え続けるわけではない
- ncursesが意図的にパフォーマンスのために保持しているメモリである

### 2. ncursesの設計思想
上記のマニュアルに記載されている通り、ncursesは意図的に以下の理由でメモリを解放しません:
- `endwin()` 後も `refresh()` を再度呼び出せるようにするため
- パフォーマンス向上のため

つまり、これは**バグではなく仕様**です。

## 対応が必要なケース

以下のような特殊なケースでは対応を検討すべきです:

### 1. 長時間実行されるデーモンプロセス
ncursesの初期化と終了を繰り返す場合、メモリが蓄積する可能性があります。ただし、2048ゲームのような通常のアプリケーションでは該当しません。

### 2. メモリリークチェックを厳格に行う必要がある場合
CI/CDパイプラインでvalgrindチェックを必須にしている場合など。

### 3. 他のメモリリークを見つけたい場合
ncursesのリークノイズにより、自分のコードのリークが埋もれてしまう可能性があります。

## 対応方法

対応が必要な場合、以下の3つの選択肢があります:

### オプション1: デバッグ用関数を使用する (非推奨)

```c
#include <ncurses.h>

#ifdef NCURSES_VERSION
extern void _nc_freeall(void);
#endif

int main() {
    initscr();
    // ... ゲームロジック ...
    endwin();

#ifdef NCURSES_VERSION
    _nc_freeall();  // デバッグ時のみメモリを解放
#endif
}
```

**デメリット:**
- `_nc_freeall()` は公式APIではなく、内部関数
- 移植性に問題がある可能性
- 将来のバージョンで削除される可能性

### オプション2: Valgrindサプレッションファイルを使用する (推奨)

`ncurses.supp` というファイルを作成:
```
{
   ncurses_leak
   Memcheck:Leak
   ...
   obj:*/libncurses.so.*
}
{
   ncurses_leak_tinfo
   Memcheck:Leak
   ...
   obj:*/libtinfo.so.*
}
```

実行時に指定:
```sh
valgrind --leak-check=full --suppressions=ncurses.supp ./a.out
```

**メリット:**
- コードを変更しなくて良い
- 自分のコードのリークは検出できる
- 標準的な対応方法

### オプション3: 何もしない (最も推奨)

通常のアプリケーションでは、このリークを無視するのが最も現実的です。

```sh
# 自分のコードのメモリリークチェック時は、ncursesのリークは目視で無視する
valgrind --leak-check=full ./2048
```

## 仕様書の要件との整合性

本プロジェクトの仕様書(en.subject.pdf)には以下の要件があります:

### Chapter III - General rules より引用
> Your program should not quite unexpectedly (segmentation fault, bus error, double free, and so forth) except for undefined behaviors.

この要件は「プログラムが予期せず終了してはいけない」という意味であり、**実行時の異常終了**を禁止しています。

### 重要な区別

| 現象 | プログラムの異常終了 | 仕様違反 |
|------|---------------------|----------|
| セグメンテーションフォルト | ✓ はい | ✓ はい |
| ダブルフリー | ✓ はい | ✓ はい |
| **メモリリーク** | ✗ いいえ | ✗ いいえ |

メモリリークは**プログラムを異常終了させません**。したがって、ncursesライブラリのメモリリークは仕様書の要件に違反しません。

さらに、仕様書では:
- ncursesライブラリの使用が明示的に許可されている
- `-Wall -Wextra -Werror` でのコンパイルが必須（**コンパイル時**の厳格さ）
- グローバル変数の制限など、**自分が書くコード**の品質が重視されている

ncursesのメモリリークは**自分が書いたコードによるものではない**ため、これらの品質要件とも矛盾しません。

## 評価(Peer Evaluation)時の考慮事項

評価者がvalgrindでメモリリークをチェックする可能性があります。その際の対応:

### 推奨アプローチ
1. **ドキュメント化**: このドキュメントを評価者に提示し、ncursesの仕様であることを説明する
2. **デモンストレーション**: サンプルコード(`example/ncurses_exit/`)で同じリークが発生することを示す
3. **自分のコードのリーク**: 自分が書いたコードからのリークが**ゼロ**であることを示す

### オプション: Valgrindサプレッションファイルの提供

評価を円滑にするため、リポジトリにサプレッションファイルを含めることも検討できます:

```sh
# 評価者向け: ncursesのリークを除外してチェックする場合
valgrind --leak-check=full --suppressions=ncurses.supp ./2048
```

ただし、**これは必須ではありません**。仕様書ではメモリリークについての要件がないためです。

## 本プロジェクトでの方針

本プロジェクト(2048ゲーム)では、**オプション3(何もしない)** を採用します。

### 理由

#### 1. 仕様書の要件を満たしている
- プログラムは異常終了しない（セグフォルト、バスエラー等なし）
- ncursesライブラリの使用は許可されている
- メモリリークは仕様書で禁止されていない

#### 2. 実害がない
- プログラム終了時にOSがメモリを回収する
- アプリケーションの性質上、長時間実行し続けることはない
- 実行中にメモリ使用量が増え続けることもない

#### 3. 技術的正当性
- ncursesライブラリの設計思想に従っている
- 自分が書いたコードは適切にメモリ管理されている
- ライブラリの内部実装の責任は利用者にはない

#### 4. コードの品質と保守性
- 非公式APIの使用を避ける
- 将来のncursesバージョンでも動作する
- コードの可読性と保守性を優先する

### 開発者・評価者へのガイドライン

- **開発時**: valgrindでメモリリークチェックを行う際は、ncursesに起因するリークは無視し、**自分が書いたコードのリークのみに注目**してください
- **評価時**: ncursesライブラリのリークは既知の仕様です。`example/ncurses_exit/`のサンプルコードで確認できます。評価対象は**学生が書いたコードによるリーク**のみです

## 参考資料
- [ncurses FAQ - Memory Leaks](https://invisible-island.net/ncurses/ncurses.faq.html#config_leaks)
- [_nc_free_and_exit(3) - Linux man page](https://linux.die.net/man/3/_nc_free_and_exit)
