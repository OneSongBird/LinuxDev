SUBDIRS = src po

@DX_RULES@

all-local: doxygen-doc

man1_MANS = doxygen-doc/man/man1/guess.1

doxygen-doc/man/man1/guess.1: doxygen-doc
	@if [ -f doxygen-doc/man/man1/guess.c.1 ]; then \
		mv -f doxygen-doc/man/man1/guess.c.1 doxygen-doc/man/man1/guess.1; \
	elif [ ! -f doxygen-doc/man/man1/guess.1 ]; then \
		echo "ERROR: man page not found!" >&2; exit 1; \
	fi

install-data-local:
	mkdir -p $(DESTDIR)/$(docdir)
	cp -a doxygen-doc/html $(DESTDIR)/$(docdir)

http:	doxygen-doc
	python3 -m http.server --directory $</html 5000