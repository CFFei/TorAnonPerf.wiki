```python
def scheduler_run():
	for chan in channels_pending:
		n_cells = channel_num_cells_writeable(chan)
		if n_cells > 0:
			flushed = 0
			while flushed < n_cells:
				to_flush = MIN(sched_max_flush_cells, n_cells - flushed)
				flushed_this = channel_flush_some_cells(chan, to_flush)
				if flushed_this <= 0:
					break;
				flushed += flushed_this;
			q_cells = channel_more_to_flush(chan)
			if flushed < n_cells:
				chan.scheduler_state = SCHED_CHAN_WAITING_FOR_CELLS;
			elif q_cells and n_cells > 0:
				smarlist_add(to_readd, chan);
			elif q_cells and n_cells <= 0:
				chan.scheduler_state = SCHED_CHAN_WAITING_TO_WRITE
			elif !q_cells and n_cells > 0:
				chan.scheduler_state = SCHED_CHAN_WAITING_FOR_CELLS
			else:
				chan.scheduler_state = SCHED_CHAN_IDLE
		else:
			chan.scheduler_state = SCHED_CHAN_WAITING_TO_WRITE
	for chan in to_readd:
		chan.scheduler_state = SCHED_CHAN_PENDING
		channels_pending.add(chan)
```

```python
def channel_num_cells_writeable(chan):
	tlschan = BASE_CHAN_TO_TLS(chan)
	circ_id = tlschan.conn.wide_circ_ids
	cell_network_size = get_cell_network_size(circ_id)
  	outbuf_len = connection_get_outbuf_len(TO_CONN(tlschan.conn))
  	n = CEIL_DIV(OR_CONN_HIGHWATER - outbuf_len, cell_network_size)
	return n
```