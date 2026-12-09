ceph version:  13.2.1
situtation:  the data pool tiered by a cache data pool and the cache tier pool's mode was readonly
reply way:
(1) create a cache tier data pool and tier the cache pool to the data pool in the readonly mode;
(2) open a file by the vim ,and write something to the file;
(3) save the file and the vim will be hanged;
