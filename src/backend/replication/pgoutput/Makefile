#-------------------------------------------------------------------------
#
# Makefile--
#    Makefile for src/backend/replication/pgoutput
#
# IDENTIFICATION
#    src/backend/replication/pgoutput
#
#-------------------------------------------------------------------------

subdir = src/backend/replication/pgoutput
top_builddir = ../../../..
include $(top_builddir)/src/Makefile.global

OBJS = \
	$(WIN32RES) \
	pgoutput.o
PGFILEDESC = "pgoutput - standard logical replication output plugin"
NAME = pgoutput

all: all-shared-lib

include $(top_srcdir)/src/Makefile.shlib

install: all installdirs install-lib
ifeq ($(PORTNAME), emscripten)
	$(LLVM_NM) -u $(OBJS) | awk '{print $$2}' | sed '/^$$/d' | sort -u > undef.txt
	$(LLVM_NM) $(OBJS) | awk '$$2 ~ /^[TDB]$$/ {print $$3}' | sed '/^$$/d' | sort -u > defs.txt
	comm -23 undef.txt defs.txt > '$(DESTDIR)$(emscripten_extension_imports_dir)/$(NAME).imports'
	rm -f undef.txt defs.txt
endif

installdirs: installdirs-lib
ifeq ($(PORTNAME), emscripten)
	$(MKDIR_P) '$(DESTDIR)$(emscripten_extension_imports_dir)'
endif

uninstall: uninstall-lib
ifeq ($(PORTNAME), emscripten)
	rm -f '$(DESTDIR)$(emscripten_extension_imports_dir)/$(NAME).imports'
endif

clean distclean: clean-lib
	rm -f $(OBJS)
