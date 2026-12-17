# כתר חדש
דרישות: Windows 10/11, Visual Studio 2022, CMake 3.21+, Qt 6, ו-vcpkg (משוכפל מ-GitHub) עבור HarfBuzz ו-ICU.

    cmake -S . -B build -DCMAKE_PREFIX_PATH=C:/Qt/<version>/msvc2022_64 -DCMAKE_TOOLCHAIN_FILE=C:/vcpkg/scripts/buildsystems/vcpkg.cmake
    cmake --build build --config Release
    ctest --test-dir build -C Release

לפני הרצה: windeployqt build/Release/NewTypesetter.exe
