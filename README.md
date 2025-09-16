# LibX11 1.8.9 for MinGW64

This repository contains libX11 1.8.9 successfully compiled for MinGW64 on Windows.

## Changes Made

### 1. Type Conflicts Resolution
- **File**: `src/xlibi18n/xim_trans.c`
- **Issue**: Conflicting type definitions between Windows headers and X11 headers
- **Solution**: Used `#define` macros instead of `typedef` to map X11 types to Windows-compatible types:
  ```c
  #define INT32 int
  #define INT16 short
  #define INT8 signed char
  #define CARD32 unsigned int
  #define CARD16 unsigned short
  #define CARD8 unsigned char
  ```

### 2. Macro Expansion Issues
- **Files**: `src/CrWindow.c` and `src/Window.c`
- **Issue**: `GetReq` macro trying to create non-existent `xCreateWindowAReq` type
- **Solution**: Replaced with direct `_XGetRequest` calls to bypass problematic macro expansion:
  ```c
  // Instead of: GetReq(CreateWindow, req);
  req = (xCreateWindowReq *) _XGetRequest(dpy, X_CreateWindow, SIZEOF(xCreateWindowReq));
  ```

### 3. Socket Function Compatibility
- **File**: `src/XlibInt.c`
- **Issue**: `ioctlsocket` expects `u_long*` on Windows but code passed `int*`
- **Solution**: Added type conversion using temporary `u_long` variable:
  ```c
  {
      u_long temp_bytes;
      ioctlsocket(ConnectionNumber(dpy), FIONREAD, &temp_bytes);
      bytes = (int)temp_bytes;
  }
  ```

## Lessons Learned

1. **Header Order Matters**: Windows and X11 headers have conflicting definitions that require careful management
2. **Macro Hygiene**: Complex macro systems can break when types don't exist in the target environment
3. **Platform-Specific APIs**: Socket functions have different signatures between Unix and Windows
4. **Canonical vs Workaround**: Direct fixes are preferable to disabling features with configure flags
5. **Type System Compatibility**: `#define` can be more flexible than `typedef` for cross-platform compatibility
6. **MinGW Compatibility**: libX11 wasn't designed for MinGW, requiring targeted compatibility patches

## Build Results

Successfully built:
- `libX11-6.dll`
- `libX11-xcb-1.dll`
- Headers installed to `/mingw64/include/X11/`
- pkg-config files: `x11.pc` and `x11-xcb.pc`

## Build Configuration

Configure command used:
```bash
PKG_CONFIG_PATH=/mingw64/lib/pkgconfig:/mingw64/share/pkgconfig \
./configure --prefix=/mingw64 --host=x86_64-w64-mingw32 \
  --disable-static --enable-shared --disable-selective-werror
```

## Environment

- **OS**: Windows with MSYS2/MinGW64
- **Compiler**: x86_64-w64-mingw32-gcc
- **libX11 Version**: 1.8.9
- **Target**: x86_64-w64-mingw32

## Warnings Remaining

The build completes successfully with some non-critical warnings:
- Old-style function definitions (cosmetic)
- Macro redefinitions (expected due to header conflicts)
- winsock2.h include order warnings (cosmetic)

These warnings do not affect functionality.

## Usage

After installation, applications can link against libX11 using:
```bash
pkg-config --cflags --libs x11
```

The libraries are installed in `/mingw64/bin/` and headers in `/mingw64/include/X11/`.