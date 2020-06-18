### Easy on Windows with WSL 2 and something like Ubuntu as your subsystem to follow these instructions

`sudo apt install mingw-w64`
`cd libraries/liblmdb`
#### x64 binaries
`make CC='x86_64-w64-mingw32-gcc' AR='x86_64-w64-mingw32-gcc-ar' SOEXT='.dll' SOLIBS='-lntdll' LDLIBS='-lntdll'`
#### x86 binaries
`make CC='i686-w64-mingw32-gcc' AR='i686-w64-mingw32-gcc-ar' SOEXT='.dll' SOLIBS='-lntdll' LDLIBS='-lntdll'`
