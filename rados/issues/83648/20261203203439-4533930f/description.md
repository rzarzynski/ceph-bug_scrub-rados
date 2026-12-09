ECSubRead and ECSubReadReply encoded the large hobject_t key up to 5x
(read) and 6x (reply) per object, because the per-object data was spread
across several parallel containers all keyed by hobject_t. This bloats
the on-wire messages and the in-memory structures.

Reorganise each message into a single map of hobject_t to a per-object
struct (ECSubReadRequest / ECSubReadResponse) holding all of that
object's fields, so the key is stored once.

Encoding is gated on SERVER_VAMPIRE: peers advertising the feature get
the compact layout, otherwise the legacy parallel-container layout is
produced; decode accepts both. The format is negotiated per connection,
so mixed-version clusters interoperate during rolling upgrades with no
operator action. All producers and consumers in both the optimised and
legacy EC backends (classic and crimson) are updated accordingly.

Add cross-version round-trip unit tests for both messages.
