Welcome to the 2D_Game wiki!

# 開発環境

- Language : C++
- IDE : CLion 2018
- Build : CMake 3.12
- OS : macOS Mojave & Windows 10
- Library : OpenGL, GLUT, OpenAL

# 導入
## macOS Mojave 10.14.2 の場合
Terminalで  
```
brew install glm
``` 
HomebrewからOpenGLとGLUTをインストール後  
```
git clone https://github.com/shinjitumala/2D_Game.git
```  
でcloneし、CLionでimportする.

CMakeLists.txtは以下

```txt:CMakeLists.txt
cmake_minimum_required(VERSION 3.12)
project(2D_Game)

set(CMAKE_CXX_STANDARD 14)

find_package(GLUT  REQUIRED)
find_package(OpenGL  REQUIRED)

add_executable(2D_Game
        main.cpp)
include_directories( ${OPENGL_INCLUDE_DIRS}  ${GLUT_INCLUDE_DIRS} )

target_link_libraries(2D_Game ${OPENGL_LIBRARIES} ${GLUT_LIBRARY} )
```

また、main.cppの`include`で
```c++:main.cpp
#include <OpenGL/OpenGL.h>
#include <GLUT/GLUT.h>
//#include <GL/gl.h>
//#include <GL/glut.h>
```

とする．
### 参考ページ
[MacユーザーのためのOpenGL始めかた](https://qiita.com/totepo18/items/b2a6bdb8054f8c9a1cbe)

## Windows 10 の場合
また、main.cppの`include`で
```c++:main.cpp
//#include <OpenGL/OpenGL.h>
//#include <GLUT/GLUT.h>
#include <GL/gl.h>
#include <GL/glut.h>
```

とする．