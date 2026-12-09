If some daemon is sending a lot of cluster log messages, we need a way to

- throttle, filter, or block them
- force them to be trimmed from the mon to avoid unbounded mon growth
