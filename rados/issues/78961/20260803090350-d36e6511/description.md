h3. Introduction

The scrubber has no distributed-tracing instrumentation today. Diagnosing a slow or stuck scrub means correlating dout lines across the primary OSD and every replica by hand — there is no single view showing how long a scrub spent in each FSM state, or where a chunk stalled (reservation, range block, sleep, waiting on replica maps, digest updates). Ceph already ships an OpenTelemetry/Jaeger integration (src/common/tracer.h); this ticket extends it to the scrubber.

h3. Goal

Emit one distributed trace per scrub session spanning the primary and all participating replicas, with a span per ScrubMachine state, inspectable in Jaeger.
