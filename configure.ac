# Process this file with autoconf to produce a configure script.
AC_PREREQ([2.69])
AC_INIT([scim-console], [0.1.0], [https://github.com/scim-im/scim-console/issues])
AC_CONFIG_SRCDIR([src/scim_console.cpp])
AC_CONFIG_HEADERS([config.h])
AC_CONFIG_AUX_DIR([build-aux])
AC_CONFIG_MACRO_DIR([m4])

AM_INIT_AUTOMAKE([foreign])

# Checks for programs.
AC_PROG_CXX
AC_PROG_CC
AC_LANG([C++])

# Checks for header files.
AC_CHECK_HEADERS([fcntl.h locale.h sys/ioctl.h sys/socket.h sys/time.h utmp.h])

# Checks for library functions.
AC_CHECK_FUNCS([memset select setlocale socket strerror wcwidth])

SCIM_REQUIRED_VERSION=1.5.0
PKG_CHECK_MODULES(SCIM, [scim >= $SCIM_REQUIRED_VERSION])

SCIM_VERSION=`$PKG_CONFIG --modversion scim`
SCIM_BINARY_VERSION=`$PKG_CONFIG --variable=scim_binary_version scim`
AC_SUBST(SCIM_VERSION)
AC_SUBST(SCIM_BINARY_VERSION)

PKG_CHECK_MODULES(CURSES, [ncursesw])

# rote must be built with the UTF-8 patch shipped in rote-utf8.patch.
AC_CHECK_HEADER([rote/rote.h], [],
                [AC_MSG_ERROR([the rote library (with rote-utf8.patch) is not found])])
AC_CHECK_LIB([rote], [rote_vt_create], [ROTE_LIBS="-lrote"],
             [AC_MSG_ERROR([the rote library (with rote-utf8.patch) is not found])],
             [$CURSES_LIBS])
AC_SUBST(ROTE_LIBS)

AC_CHECK_LIB([util], [forkpty], [UTIL_LIBS="-lutil"])
AC_SUBST(UTIL_LIBS)

AC_CONFIG_FILES([
Makefile
src/Makefile
])
AC_OUTPUT
