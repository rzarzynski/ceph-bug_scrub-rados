Hi, I noticed, that when filestore OSDs are used, used space is reported incorrectly:

filestore:

    POOL                ID     PGS     STORED      OBJECTS     USED        %USED     MAX AVAIL 
    sata               2     256     4.5 TiB       1.29M     4.5 TiB     41.43       2.1 TiB 

bluestore:
    POOL                  ID     PGS      STORED      OBJECTS     USED        %USED     MAX AVAIL 
    vm                     3     1024      11 TiB       3.71M      30 TiB     59.28       6.9 TiB 

both pools have size=3, on all-bluestore pool, USED space is correctly reported as 3x STORED, on filestore pool, value is the same..
