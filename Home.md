Welcome to the 2048 wiki!
---

## ncursesとは？

**ncurses** (new curses) は、テキストベースのユーザーインターフェース (TUI) を構築するためのCライブラリです。端末画面上でカーソル移動、色付け、ウィンドウ管理などを行い、対話的なコンソールアプリケーションを作成できます。

### 主な特徴
- 端末非依存: 様々な端末タイプに対応
- 画面制御: カーソル位置の自由な移動、文字の装飾
- ウィンドウ管理: 複数のウィンドウやパネルを扱える
- キー入力処理: 特殊キー(矢印キー、ファンクションキー等)のサポート

### 基本的な関数

#### 初期化・終了
- `initscr()` - ncursesモードを開始
- `endwin()` - ncursesモードを終了
- `cbreak()` - バッファリングを無効化(1文字ずつ入力を受け付ける)
- `noecho()` - 入力文字を画面に自動表示しない
- `keypad(win, TRUE)` - 特殊キー(矢印キーなど)を有効化

#### ウィンドウ操作
- `newwin(height, width, y, x)` - 新しいウィンドウを作成
- `delwin(win)` - ウィンドウを削除
- `box(win, vert, hor)` - ウィンドウに枠線を描画
- `wrefresh(win)` - ウィンドウの内容を画面に反映

#### 文字出力
- `printw(fmt, ...)` - `stdscr`に文字列を出力(printfライク)
- `mvprintw(y, x, fmt, ...)` - カーソルを移動してから出力
- `wprintw(win, fmt, ...)` - 指定ウィンドウに出力
- `mvwprintw(win, y, x, fmt, ...)` - ウィンドウ内の指定座標に出力

#### 文字装飾
- `attron(attr)` / `attroff(attr)` - 属性のON/OFF
- `wattron(win, attr)` / `wattroff(win, attr)` - ウィンドウ版
- 主な属性: `A_REVERSE`(反転), `A_BOLD`(太字), `A_UNDERLINE`(下線)

#### 入力処理
- `getch()` - `stdscr`から1文字入力を取得
- `wgetch(win)` - 指定ウィンドウから入力を取得
- 特殊キー定数: `KEY_UP`, `KEY_DOWN`, `KEY_LEFT`, `KEY_RIGHT`, `KEY_ENTER`など

#### 画面情報
- `LINES` - 端末の行数
- `COLS` - 端末の列数

#### その他
- `clear()` / `wclear(win)` - 画面/ウィンドウをクリア
- `refresh()` / `wrefresh(win)` - 画面を更新
- `move(y, x)` / `wmove(win, y, x)` - カーソルを移動

### 基本的な使用パターン
```c
initscr();              // 初期化
cbreak();               // バッファリング無効化
noecho();               // エコー無効化
keypad(stdscr, TRUE);   // 特殊キー有効化

// ... メイン処理 ...

endwin();               // 終了
```

## 参考
- https://www.kushiro-ct.ac.jp/yanagawa/ex-2017/2-game/01.html
- https://labex.io/tutorials/c-creating-a-2048-game-in-c-298825
- https://github.com/golang-standards/project-layout/tree/master