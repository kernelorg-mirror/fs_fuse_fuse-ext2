##
## Toplevel Makefile.am
##

INCLUDES	= @FUSE_CFLAGS@

sbin_PROGRAMS	= ext2fs

ext2fs_SOURCES	= ext2fs.c
ext2fs_LDADD	= @FUSE_LIBS@ @EXT2_LIBS@

EXTRA_DIST	= autogen.sh

