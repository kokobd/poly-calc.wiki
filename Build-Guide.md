The project is managed by CMake, and all dependencies are included in this repository.
You must download and install cmake (at lease 3.8) from [the official site](https://cmake.org/download/) if you haven't.
You should also have a working C++14 compatible compiler installed.

This will generate a native build system:
```sh
git clone https://github.com/zelinf/poly-calc.git
cd poly-calc
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Release ..
```

If you are on a unix-like system, the generated build system is usually make-based.
```sh
make
```

If you are on a windows system with Visual Studio installed, the generated build system is usually a VS solution.
Open the solution in Visual Studio, then build it from within VS.

To run tests, executes
```sh
ctest
```
in the build directory.

You can explicitly choose the generated build system with `-G` option to `cmake`. A list of supported generators
is listed [here](https://cmake.org/cmake/help/v3.8/manual/cmake-generators.7.html) on CMake's official site.