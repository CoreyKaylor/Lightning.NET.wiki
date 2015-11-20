Download Mingw-w64 http://sourceforge.net/projects/mingw-w64/?source=typ_redirect

For the installation choose x86_x64 and also choose SJLJ. This allows targeting both x86 and x64 with gcc.

For x64 output just run mingw32-make
For x86 output add the -m32 flag to gcc
Output will still be named liblmdb.so, but it can just be renamed to lmdb.dll