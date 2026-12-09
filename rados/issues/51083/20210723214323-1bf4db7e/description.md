We're seeing something strange currently. Our cluster is filling up faster than it should, and I assume it has something to do with the upgrade from Nautilus to Pacific.

Attached is a graph of @.pgmap.data_bytes@ (yellow) and @.pgmap.bytes_used@ (green), the latter multiplied by 3 because most pools have size=3 (some have size=2) over the last 30 days. As you can see, the raw capacity is increasing significantly faster than the "real", used capacity.

Most of the "real" increase is in CephFS, and we haven't upgraded the MDS yet. Maybe that matters.

How can I find out where the capacity is vanishing?
