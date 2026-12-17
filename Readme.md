[giflib](https://giflib.sourceforge.net/) does not provide native CMake build support. This repository adds the necessary build files and adaptations, with a particular focus on Windows.


# Usage


```sh
SET VERSION=6.1.3
SET INSTALL_DIR=C:\win64

git clone https://github.com/zdenop/giflib-cmake.git
cd giflib-cmake

curl -fL --retry 5 --retry-delay 5 -o giflib-%VERSION%.tar.gz "https://downloads.sourceforge.net/project/giflib/giflib-6.x/giflib-%VERSION%.tar.gz"
tar xzf giflib-%VERSION%.tar.gz --strip-components=1
patch -p 1 <giflib-%VERSION%-msvc.patch

cmake -Bbuild.msvc -DCMAKE_INSTALL_PREFIX=%INSTALL_DIR% -DCMAKE_PREFIX_PATH=%INSTALL_DIR%
cmake --build build.msvc --config Release --target install
```