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
	for(i=0; i<num_chans; i++){
		circ = ewma_pick_active_circuit(chan->cmux, chan->cmux->ewma_policy_data_t);
		if(circ->num_cells < sync_num)
			sync_num = circ->n_chan_cells->n.
	}
	return sync_num;
}
```

## circuit sort

1. [x] minheap (using EWMA).
2. [ ] maxheap.

