## channel flush

each time channels flush same number of cells.

1. [x] recursive channel_flush.
2. [x] pick bulk circuit as dummy.
3. [x] the choice of the number of cells flushed.


```c
MOCK_IMPL(ssize_t, channel_flush_sync_cells, (channel_t *chan, ssize_t num_cells)) {
	/*flush highest priority circuit first*/
	flushed = chan_flush_from_first_active_circuit(chan, num_cells);
	while(num_cells <= flushed && circuitmux_num_cells(chan->cmux)>0){
		clamped = num_cells - flushed;
		/*flush lowest priority circuit as dummy traffic*/
		flushed += chan_flush_from_last_active_circuit(chan, clamped);
	}
	if(num_cells - flushed > 0){
		dummy = num_cells - flushed;
		chan_flush_dummy_cells(chan, dummy);
	}
}
```

```c
ssize_t get_sync_num(){
	/*get global chan*/
	/*get first circuit for each chan*/
	sync_num = MAXIMUM_SIZE;
	if(all_channels && smartlist_len(all_channels)>0){
		SMARTLIST_FOREACH_BEGIN(all_channels, channel_t *, curr){
			circ = curr->cmux->policy->pick_active_circuit(curr->cmux, curr->cmux->policy_data)
			if(circ->num_cells < sync_num)
				sync_num = circ->num_cells;
		}
		SMARTLIST_FOREACH_END(curr);
	}
	return sync_num;
}
```

```c
MOCK_IMPL(sszie, channel_flush_some_cells), (channel_t *chan, ssize_t num_cells)){
	channel_flush_sync_cells(chan, get_sync_num());
}
```

## circuit sort

1. [x] minheap (using EWMA).
2. [ ] maxheap.

## Change list 1

1. `scheduler.c cf1->cf2`
2. `scheduler.c cf3->cf4`
3. `scheduler.c cf5->cf6`
4. `scheduler.c cf7->cf8`
5. `scheduler.c cf1->cf2`
6. `channel.h cf9->cf10`
7. `channel.c cf11->cf12`

