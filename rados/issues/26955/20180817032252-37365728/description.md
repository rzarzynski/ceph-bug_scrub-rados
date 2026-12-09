We had done pre-split and increased split multiple, etc, at the beginning of building cluster in order to reduce the performance impact of dir splitting. But with the number of objects increased to hundreds millions, our clusters would stilll experience dir splitting, which would bring performance impact to the online traffic.

So we add this switch to easily control filestore dir splitting, that could turn it off dynamically when there is heavy online traffic, and turn it on again at night when traffic is very low.
