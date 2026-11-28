dnl Require autoconf version >= 2.69
AC_PREREQ([2.69])


dnl ############# Initialization

AC_INIT([dvbshout], [0.3], [njh@aelius.com])
AC_CONFIG_SRCDIR([src/dvbshout.c])
AC_CONFIG_AUX_DIR([build-aux])
AC_CONFIG_HEADERS([src/config.h])

AM_INIT_AUTOMAKE([1.11 foreign -Wall])
AM_SILENT_RULES([yes])


dnl ############# Compiler and tools Checks

AC_PROG_CC


dnl ############## Library Checks

m4_ifndef([PKG_CHECK_MODULES],
  [m4_fatal([pkg-config autoconf macros (pkg.m4) not found - please install pkg-config])])

PKG_CHECK_MODULES([SHOUT], [shout >= 2.2])
PKG_CHECK_MODULES([ORTP], [ortp >= 0.9.1])


dnl ############## Header Checks

AC_CHECK_HEADERS([linux/dvb/frontend.h linux/dvb/dmx.h], [],
  [AC_MSG_ERROR([Linux DVB API headers not found])])


dnl ############## Final Output

AC_CONFIG_FILES([Makefile src/Makefile])
AC_OUTPUT
