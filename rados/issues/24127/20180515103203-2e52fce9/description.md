Compilers like GCC and clang are sometimes able to make suggestions when a user makes certain
common mistakes for which the intent can be guessed at. Since usability is important, it might 
be worth investigating this idea for the ceph command line tool.

For example, if an OSD process is running, the "osd purge" command could suggest that the user kill
the process and try again.

Such messages could be gradually integrated.
