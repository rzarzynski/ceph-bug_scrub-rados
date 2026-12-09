<pre>
/home/ideepika/ceph-secondary/ceph/src/common/StackStringStream.h: In instantiation of ‘StackStringBuf<SIZE>::StackStringBuf() [with long unsigned int SIZE = 4096]’:
/home/ideepika/ceph-secondary/ceph/src/common/StackStringStream.h:95:76:   required from ‘StackStringStream<SIZE>::StackStringStream() [with long unsigned int SIZE = 4096]’
/usr/include/c++/9/bits/unique_ptr.h:857:30:   required from ‘typename std::_MakeUniq<_Tp>::__single_object std::make_unique(_Args&& ...) [with _Tp = StackStringStream<4096>; _Args = {}; typename std::_MakeUniq<_Tp>::__single_object = std::unique_ptr<StackStringStream<4096> >]’
/home/ideepika/ceph-secondary/ceph/src/common/StackStringStream.h:130:35:   required from here
/home/ideepika/ceph-secondary/ceph/src/common/StackStringStream.h:35:51: error: no matching function for call to ‘boost::container::small_vector<char, 4096, boost::container::new_allocator<char> >::small_vector(<brace-enclosed initializer list>)’
   35 |     : vec{SIZE, boost::container::default_init_t{}}

</pre>
