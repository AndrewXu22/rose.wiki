# Platform specific installation tips

## RedHat 7

**Problem when running ./build**


checking for glibtool...
+ /usr/bin/libtoolize --force --copy --ltdl --automake
libtoolize: `COPYING.LIB' not found in `/usr/share/libtool/libltdl'
libtool error: you may need to install libtool development package

**Solution:**

sudo yum install libtool-ltdl-devel