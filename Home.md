Welcome to the 2D_Game wiki!
# 覚書き
##  OpenGL & GLUT の主な関数
- **`void glutInit(int *argcp, char **argv);`**
GLUT および OpenGL 環境を初期化.引数には main の引数をそのまま渡す.この関数によって引数の内容が変更される.プログラム自身で処理すべき引数があるときは, この後で処理する.

- **`void glutInitWindowSize(int width, int height);`**
ウィンドウサイズの初期値の設定．この関数が呼ばれた後に作られるウィンドウのウィンドウサイズを決める.
この関数を使用しなかった場合、デフォルトの初期値(300px x 300px)でウィンドウが作られる.

- **`void glutReshapeWindow(int width, int height);`**
カレントウィンドウのウィンドウサイズを変更する.

- **`void glutFullScreen(void);`**
ウィンドウサイズを全画面表示に変更する．

- **`void glutInitDisplayMode(unsigned int mode);`**
ディスプレイの表示モードを設定する. mode に GLUT_RGBA を指定した場合は, 色の指定を RGB (赤緑青, 光の三原色) で行えるようにする. 他にインデックスカラーモード (GLUT_INDEX) も指定できる. 後者はうまく使えば効率の良い表示が行えるが, それなりに面倒なので, ここではお任せで使える RGBA モードを使う.

- **`int glutCreateWindow(char *name);`**
ウィンドウを開く. 引数 name はそのウィンドウの名前の文字列で, タイトルバーなどに表示される. 以降の OpenGL による図形の描画等は, 開いたウィンドウに対して行われる. なお, 戻り値は開いたウィンドウの識別子.

- **`void glutDisplayFunc(void (*func)(void));`**
引数 func は開いたウィンドウ内に描画する関数へのポインタ. ウィンドウが開かれたり, 他のウィンドウによって隠されたウィンドウが再び現れたりして, ウィンドウを再描画する必要があるときに, この関数が実行される. したがって, この関数内で図形表示を行う.

- **`void glutMainLoop(void);`**
無限ループ. この関数を呼び出すことで, プログラムはイベントの待ち受け状態になる.

### 参考ページ
[GLUTによる「手抜き」OpenGL入門](https://tokoik.github.io/opengl/libglut.html),
[GLUTでのウィンドウサイズ制御](https://plaza.rakuten.co.jp/wasserblau/diary/200610220000/)