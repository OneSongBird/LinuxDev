CFLAGS = -std=c99 -pedantic -Wall -Wextra
if COND_GCOV
CFLAGS += -O0 -g -fprofile-arcs -ftest-coverage
else
CFLAGS += -O3 -g3
endif

include_HEADERS = buf.h
lib_LTLIBRARIES = libbuf.la
libbuf_la_LDFLAGS = -version-info 0:0:0
libbuf_la_SOURCES = buf.c

gcov:
	gcov -o .libs buf -t -k -b | egrep -v '[[:digit:]]:[ /][*]'