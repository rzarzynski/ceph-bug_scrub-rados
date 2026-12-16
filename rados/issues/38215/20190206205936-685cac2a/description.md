Instead of adding an individual bulk operation for rm-omap like in https://github.com/ceph/ceph/pull/22379, I suggest we add this in a more general way:  For example

ceph-objectstore-tool --data-path ... --op bulk --file - <<END
objname rm-omap key1
objname rm-omap key2
objname rm-omap key3
objname add-omap newkey keyvaluefilename 
END

Of course, --file - would be illegal as part of the bulk paramaters since stdin is already reading the bulk parameters.  This kind of operation would not have to open and close the objectstore so would perform better.
