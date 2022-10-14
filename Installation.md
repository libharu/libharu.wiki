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
Or install a binary package using vcpkg.

# Cygwin/MSYS
See _Linux/UNIX_ for a generic approach.