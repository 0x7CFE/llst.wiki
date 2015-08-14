# Supported platforms

<table>
  <tr>
    <th>OS</th><th>Arch</th><th>Soft</th><th>JIT</th>
  </tr>
  <tr>
    <td>Debian</td><td>ARM</td><td>+</td><td>-</td>
  </tr>
  <tr>
    <td>Ubuntu</td><td>x86</td><td>+</td><td>+</td>
  </tr>
  <tr>
    <td>Ubuntu</td><td>x86-64</td><td>+</td><td>+</td>
  </tr>
  <tr>
    <td>Ubuntu</td><td>amd64</td><td>+</td><td>+</td>
  </tr>
  <tr>
    <td>FreeBSD</td><td>x86</td><td>+</td><td>+</td>
  </tr>
  <tr>
    <td>Mac OS X 10.8</td><td>x86</td><td>+</td><td>?</td>
  </tr>
  <tr>
    <td>Mac OS X 10.8</td><td>PowerPC</td><td>+</td><td>?</td>
  </tr>
  <tr>
    <td>Arch Linux</td><td>x86</td><td>+</td><td>+</td>
  </tr>
  <tr>
    <td>Cygwin/Win32</td><td>x86</td><td>+</td><td>?</td>
  </tr>
  <tr>
    <td>MinGW/Win32</td><td>x86</td><td>+</td><td>?</td>
  </tr>
  <tr>
    <td>Windows 7</td><td>x86</td><td>-</td><td>-</td>
  </tr>
</table>

# Ubuntu x86

```
sudo apt-get install g++ cmake libreadline-dev llvm-3.3-dev
git clone https://github.com/0x7CFE/llst.git
cd llst
mkdir build && cd build
cmake ..
make
```

# Ubuntu amd64/ARM

```
sudo apt-get install cmake ia32-libs g++-multilib libreadline-dev:i386 llvm-3.3-dev:i386
git clone https://github.com/0x7CFE/llst.git
cd llst
mkdir build && cd build
cmake ..
make
```

# CMake variables

<table>
  <tr>
    <th>Name</th><th>Default</th><th>Description</th>
  </tr>
  <tr>
    <td>USE_READLINE</td><td>On</td><td>Should we use the GNU readline and history libraries?</td>
  </tr>
  <tr>
    <td>USE_LLVM</td><td>Off</td><td>Should we use LLVM to build JIT?</td>
  </tr>
  <tr>
    <td>USE_POD2MAN</td><td>On</td><td>Should we use pod2man to build the documentation (we will create empty docs otherwise)?</td>
  </tr>
  <tr>
    <td>BUILD_TESTS</td><td>Off</td><td>Should we build tests?</td>
  </tr>
  <tr>
    <td>CMAKE_BUILD_TYPE</td><td></td><td>This statically specifies what build type (configuration) will be built in this build tree. Possible values are empty, Debug, Release, RelWithDebInfo and MinSizeRel. This variable is only meaningful to single-configuration generators (such as make and Ninja)</td>
  </tr>
  <tr>
    <td>CMAKE_CXX_COMPILER</td><td></td><td>C++ compiler</td>
  </tr>
  <tr>
    <td>CMAKE_TOOLCHAIN_FILE</td><td></td><td>Path to toolchain file</td>
  </tr>
</table>

## Examples

1. Run tests: `~/llst/build $ cmake .. -DBUILD_TESTS=On && make check`
2. Build with mingw: `~/llst/build $ cmake .. -DCMAKE_TOOLCHAIN_FILE=../cmake/toolchain/mingw32.cmake -DUSE_READLINE=Off && make`
3. Build JIT: `~/llst/build $ cmake .. -DUSE_LLVM=On && make`
3. Build with clang: `~/llst/build $ cmake .. -DCMAKE_CXX_COMPILER=clang++ && make`