TESTS_ENVIRONMENT = CK_VERBOSITY=$(CK_VERBOSITY) LD_LIBRARY_PATH=$(top_builddir)/src/.libs:$$LD_LIBRARY_PATH
TESTS = test_buf
check_PROGRAMS = test_buf

.ts.c:
	checkmk $< > $@

AM_CFLAGS = -I$(top_builddir)/src @CHECK_CFLAGS@
LDADD = $(top_builddir)/src/libbuf.la @CHECK_LIBS@

AM_LDFLAGS = -no-install