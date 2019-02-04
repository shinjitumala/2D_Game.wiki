# 覚書き

## GLFWの主な関数

- **`int glfwInit(void)`** : GLFWを初期化する．ほかの全てのGLFWの関数を実行する前に実行する必要がある．初期化に成功すれば`GL_TRUE`(値は1)、失敗すれば`GL_FALSE`(値は0) を返す．

- **`GLFWwindow *glfwCreateWindow(int width, int height, const char *title, GLFWmonitor *monitor, GLFWwindow *share)`** : GLFWのウィンドウを作成する．戻り値は作成したウィンドウのハンドル．ウィンドウが開けなければ`NULL`を返す．
  - **monitor**  
ウィンドウをモニタ(ディスプレイ) の全面に表示するとき(フルスクリーンモード)、表示するモニタを指定する．フルスクリーンモードでなければNULLを指定する．
  - **share**  
引数`share`に他のウィンドウのハンドルを指定すれば、そのウィンドウとテクスチャなどのリソースを共有する．`NULL`を指定すれば、リソースの共有は行わない．

- **`void glfwMakeContextCurrent(GLFWwindow *const window)`** : 引数`window`に指定したハンドルのウィンドウのレンダリングコンテキストをカレント(処理対象)にする．レンダリングコンテキストは描画に用いられる情報で、ウィンドウごとに保持される．図形の描画はこれをカレントに設定したウィンドウに対して行われる．
  - **window**  
OpenGLの処理対象とするウィンドウのハンドル．

- **`void glClearColor(GLfloat R, GLfloat G, GLfloat B, GLfloat A)`** : 後に`glClear(GL_COLOR_BUFFER_BIT)`でウィンドウを塗り潰す色を指定する．
  - **A**  
アルファ値．OpenGLでは不透明度として扱われる(0で透明、1で不透明)．

## OpenGL 4.2 のデータ型
|OpenGLのデータ型|最小ビット数|C/C++のデータ型|説明|
|:------------:|:--------:|:-----------:|:--:|
|`GLboolean`|1||論理値|
|`GLbyte`||||
|||||
|||||
|||||
|||||
|||||
|||||