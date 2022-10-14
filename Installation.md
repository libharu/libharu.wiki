# Linux/UNIX

Unpack the libharu package.

```bash
tar -xvzf libharu-X.X.X.tar.gz
mkdir build
cd build
cmake ../libharu-X.X.X
```

Build the library and install.
The default install paths are /usr/local/include and /usr/local/lib directories.
```bash
make clean
make
make install
```

# macOS
```
brew install libharu
```

# Windows (except cygwin/MSYS)
libharu uses CMake.

## VCPKG
Alternatively, you can build and install libHaru using [vcpkg](https://github.com/Microsoft/vcpkg/) dependency manager:

```bash
git clone https://github.com/Microsoft/vcpkg.git
cd vcpkg
./bootstrap-vcpkg.sh
./vcpkg integrate install
./vcpkg install libharu
```

The libHaru port in vcpkg is kept up to date by Microsoft team members and community contributors. If the version is out of date, please [create an issue or pull request](https://github.com/Microsoft/vcpkg) on the vcpkg repository.

# Cygwin/MSYS
See _Linux/UNIX_ for a generic approach.