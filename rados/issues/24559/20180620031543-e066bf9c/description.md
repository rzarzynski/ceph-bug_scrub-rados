The parameter of decompress changes from 'bufferlist::iterator' to 'bufferlist::const_iterator', but chis change miss class QatAccel, and so the building could not be successful for QAT environment with '-DWITH_QATZIP=ON'.

bug fix commit: https://github.com/ceph/ceph/pull/22609
