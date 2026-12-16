1, New a object of SafeTimer().
2, call init.
3, call add_event_after.
4, call shutdown.
5, call init again.
6, call add_event_after again.
   The event can't be added. Because the stopping is True.
   !stop.png!
I think it should set stopping to false in init function.
