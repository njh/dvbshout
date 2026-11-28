bin_PROGRAMS = dvbshout

dvbshout_SOURCES = \
	dvbshout.h \
	dvbshout.c \
	mpa_header.c \
	mpa_header.h \
	parse_config.c \
	pes.c \
	tune.c

AM_CFLAGS = -Wall $(SHOUT_CFLAGS) $(ORTP_CFLAGS)
dvbshout_LDADD = $(SHOUT_LIBS) $(ORTP_LIBS)
