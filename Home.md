Welcome to the 2D_Game wiki!

# 開発環境

- Language : C++
- IDE : CLion 2018
- Build : CMake 3.12
- OS : macOS Mojave & Windows 10
- Library : OpenGL, GLFW, GLEW, OpenAL

# 導入
## macOS Mojave 10.14.2 の場合
Terminalで  
```
brew install glm
``` 
```
brew install glfw
``` 
```
brew install glew
``` 
HomebrewからOpenGLとGLFWとGLEWをインストール後  
```
git clone https://github.com/shinjitumala/2D_Game.git
```  
でcloneし、CLionでimportする.  

**注) GLFWに関して、FindGLFW.cmakeがデフォルトで入っていない．そのため自分で用意する必要がある．**  
まず、`/Applications/CLion.app/Contents/bin/cmake/mac/share/cmake-3.12/Modules` に**FindGLFW.cmake**を作り、Atomなどのテキストエディタで開く.
```
/Applications/CLion.app/Contents/bin/cmake/mac/share/cmake-3.12/Modules$ touch FindGLFW.cmake
/Applications/CLion.app/Contents/bin/cmake/mac/share/cmake-3.12/Modules$ atom FindGLFW.cmake
```
中身は、以下のページを参照．一番おすすめなのは一番最初のページ．
- [CMake で GLFW を見つける](https://qiita.com/benikabocha/items/152bc3a34a0c1e270252)
- [FindGLFW.cmake · GitHub](https://gist.github.com/Caellian/9be4a8a617e59ec3eee93b37a9cf19c9)
- [OpenSubdiv/FindGLFW.cmake at master · PixarAnimationStudios ...](https://github.com/PixarAnimationStudios/OpenSubdiv/blob/master/cmake/FindGLFW.cmake)

CMakeLists.txtは以下

```txt:CMakeLists.txt
cmake_minimum_required(VERSION 3.12)
project(2D_Game)

set(CMAKE_CXX_STANDARD 17)

find_package(GLFW  REQUIRED)
find_package(GLEW  REQUIRED)
find_package(OpenGL  REQUIRED)

add_executable(2D_Game
        main.cpp)
include_directories( ${GLFW_INCLUDE_DIRS} ${OPENGL_INCLUDE_DIRS}  ${GLEW_INCLUDE_DIRS} )

target_link_libraries(2D_Game ${GLFW_LIBRARIES} ${OPENGL_LIBRARIES} ${GLEW_LIBRARIES} )
```

また、main.cppの`include`で
```c++:main.cpp
#include <OpenGL/OpenGL.h>
#include <GLFW/glfw3.h>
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