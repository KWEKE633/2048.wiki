# ncursesでAAをタイル状に出力する方法

## 概要
ncursesを使用してASCIIアート（AA）をタイル状に並べて表示する方法について説明します。

## 目標
以下のようなAAをタイル状に配置したい：
```
        :::   ::::::::
     :+:+:  :+:    :+:
      +:+  +:+        
     +#+  +#++:++#+   
    +#+  +#+    +#+   
   #+#  #+#    #+#    
####### ########      
```

## 基本的な実装方法

### 1. mvprintw()を使用した基本的な配置
```c
#include <ncurses.h>

void draw_aa_tile(int start_y, int start_x) {
    mvprintw(start_y + 0, start_x, "        :::   ::::::::");
    mvprintw(start_y + 1, start_x, "     :+:+:  :+:    :+:");
    mvprintw(start_y + 2, start_x, "      +:+  +:+        ");
    mvprintw(start_y + 3, start_x, "     +#+  +#++:++#+   ");
    mvprintw(start_y + 4, start_x, "    +#+  +#+    +#+   ");
    mvprintw(start_y + 5, start_x, "   #+#  #+#    #+#    ");
    mvprintw(start_y + 6, start_x, "####### ########      ");
}

int main() {
    initscr();
    
    // タイル状に配置
    for (int row = 0; row < 3; row++) {
        for (int col = 0; col < 4; col++) {
            draw_aa_tile(row * 8, col * 22);  // 8行間隔、22文字間隔
        }
    }
    
    refresh();
    getch();
    endwin();
    return 0;
}
```

### 2. 配列を使用した効率的な実装
```c
#include <ncurses.h>

const char* aa_lines[] = {
    "        :::   ::::::::",
    "     :+:+:  :+:    :+:",
    "      +:+  +:+        ",
    "     +#+  +#++:++#+   ",
    "    +#+  +#+    +#+   ",
    "   #+#  #+#    #+#    ",
    "####### ########      "
};

#define AA_HEIGHT 7
#define AA_WIDTH 22

void draw_aa_tile(int start_y, int start_x) {
    for (int i = 0; i < AA_HEIGHT; i++) {
        mvprintw(start_y + i, start_x, "%s", aa_lines[i]);
    }
}

void draw_tiled_pattern(int rows, int cols) {
    for (int row = 0; row < rows; row++) {
        for (int col = 0; col < cols; col++) {
            draw_aa_tile(row * (AA_HEIGHT + 1), col * AA_WIDTH);
        }
    }
}
```

### 3. 画面サイズに応じた動的配置
```c
void auto_tile_aa() {
    int max_y, max_x;
    getmaxyx(stdscr, max_y, max_x);
    
    int tiles_y = max_y / (AA_HEIGHT + 1);  // +1は行間
    int tiles_x = max_x / AA_WIDTH;
    
    draw_tiled_pattern(tiles_y, tiles_x);
}
```

## 主要なncurses関数

### mvprintw(y, x, format, ...)
- 指定した座標(y, x)に文字列を出力
- printfと同様のフォーマット指定が可能

### getmaxyx(win, y, x)
- ウィンドウのサイズを取得
- 動的なレイアウト調整に使用

### refresh()
- 画面バッファの内容を実際の画面に反映
- 描画後は必ず呼び出す

## 実装のポイント

1. **座標計算**: タイルの配置間隔を適切に計算
2. **画面サイズ考慮**: getmaxyx()で画面サイズに応じた配置
3. **効率性**: 配列やループを活用して冗長性を削減
4. **可読性**: 関数を分割して保守性を向上

## 応用例

- ゲームのタイルマップ表示
- パターン背景の生成
- ロゴやアイコンの繰り返し表示