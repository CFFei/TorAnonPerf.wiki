> Brief Circuit mux/cell selection abstraction

```C
MOCK_DECL(smartlist_t *, circuit_get_global_list, (void));
origin_circuit_t *circuit_get_by_global_id (uint32_t id);
```

```C
typedef struct circuitmux_policy_s circuitmux_policy_t;
circuit_t * (*pick_active_circuit)(circuitmux_t *cmux, circuitmux_policy_data_t *pol_data);
void circuitmux_set_policy(circuitmux_t *cmux, const circuitmux_policy_t *pol);
```

## Operations of circuitmux
A circuitmux is a collection of circuits; it tracks which subset of the attached circuits are active (i.e., have cells available to transmit) and how many cells on each. It expose three distinct interfaces to other components:

`circuitmux_get_first_active_circuit()` Pick one of the circuitmux's active circuits to send cells from.

`circuitmux_notify_xmit_cells()` Notify the circuitmux that cells have been sent on a circuit.

`circuitmux_attach_circuit()` Attach a circuit to the circuitmux; this will allocate any policy-specific data wanted for this circuit and add it to the active circuits list if it has queued cells.

## Operations of policy
Circuitmux_policy_t data structure contains a table of function pointers implementing a circuit selection policy. Circuitmux policies can be manipulated with:

`circuitmux_get_policy` Return the current policy for a circuitmux_t, if any.

`circuitmux_clear_policy` Remove a policy installed on a circuitmux_t, freeing all associated data. The circuitmux will revert to the built-in round-robin behavior.


## EWMA Policy
The structure `cell_ewma_t` keeps track of how many cells a circuit has transferred recently. It keeps an EWMA of the number of cells flushed from the circuit queue onto a connection in `channel_flush_from_first_active_circuit()`.

The structure `ewma_policy_data_t` maintains the priority queue of `cell_ewma_t` for circuits with queued cells waiting for room to free up on the channel that owns this circuitmux. Kept in heap order according to EWMA.

## Channel

Function `channel_flush_some_cells` tries to flush cells to the lower layer. This is called by the lower layer to indicate that it wants more cells; it will try to write up to `num_cells` cells from the channel's cell queue or from circuits active on that channel, or as many as it has available if `num_cells == -1`.

Function `channel_flush_from_first_active_circuit` pulls as many cells as possible (but no more than `max`) from the queue of the first active circuit on `chain`, and write them to `chan->outbuf`. 

Function `circuitmux_get_first_active_circuit` picks a circuit to send from, using the active circuits list or a circuitmux policy if one is available. If we would rather send a destroy cell, return `NULL` and set `destroy_queue_out` to the destroy queue. If we have nothing to send, set `destroy_queue_out` to `NULL` and return `NULL`.

Function `pick_active_circuit` chooses a circuit.

```c
channel_flush_some_cells(){
	channel_flush_from_first_active_circuit(){
		circuitmux_get_first_active_circuit(){
			pick_active_circuit();
		}
	}
}
```

## Scheduler

`sched_max_flush_cells=16` maximum cells to flush in a single call to `channel_flush_some_cells()`; setting this low means more calls, but too high and we could overshoot `shed_q_high_water`.

```c
n_cells = channel_num_cells_writeable(chan);
flushed = 0;
while(flushed < n_cells){
	flushed_this_time = channel_flush_some_cells(chan, MIN(ched_max_flush_cells, (size_t)n_cells - flushed));
	if(flushed_this_time <=0) break;
	flushed += flushed_this_time;
}
if(flushed < n_cells){
	chan->scheduler_state = SCHED_CHAN_WAITING_FOR_CELLS;
}else{
	if(channel_more_to_flush(chan)){
		if(channel_num_cells_writeable(chan)>0){
			if(!to_read)to_read=smartlist_new();
			smartlist_add(to_read, chan);
		}else{
			chan->scheduler_state = SCHED_CHAN_WAITING_TO_WRITE;
		}
	}else{
		if(channel_num_cells_writeable(chan)>0){
			chan->scheduler_state = SCHED_CHAN_WAITING_FOR_CELLS;
		}else{
			chan->scheduler_state = SCHED_CHAN_IDLE;
		}
	}
}
```


```c
STATIC void channel_tls_common_init(channel_tls_t *tlschan)
{
  channel_t *chan;

  tor_assert(tlschan);

  chan = &(tlschan->base_);
  channel_init(chan);
  chan->magic = TLS_CHAN_MAGIC;
  chan->state = CHANNEL_STATE_OPENING;
  chan->close = channel_tls_close_method;
  chan->describe_transport = channel_tls_describe_transport_method;
  chan->free = channel_tls_free_method;
  chan->get_overhead_estimate = channel_tls_get_overhead_estimate_method;
  chan->get_remote_addr = channel_tls_get_remote_addr_method;
  chan->get_remote_descr = channel_tls_get_remote_descr_method;
  chan->get_transport_name = channel_tls_get_transport_name_method;
  chan->has_queued_writes = channel_tls_has_queued_writes_method;
  chan->is_canonical = channel_tls_is_canonical_method;
  chan->matches_extend_info = channel_tls_matches_extend_info_method;
  chan->matches_target = channel_tls_matches_target_method;
  chan->num_bytes_queued = channel_tls_num_bytes_queued_method;
  chan->num_cells_writeable = channel_tls_num_cells_writeable_method;
  chan->write_cell = channel_tls_write_cell_method;
  chan->write_packed_cell = channel_tls_write_packed_cell_method;
  chan->write_var_cell = channel_tls_write_var_cell_method;

  chan->cmux = circuitmux_alloc();
  if (cell_ewma_enabled()) {
    circuitmux_set_policy(chan->cmux, &ewma_policy);
  }
}
```

```c
static int channel_tls_num_cells_writeable_method(channel_t *chan)
{
  size_t outbuf_len;
  ssize_t n;
  channel_tls_t *tlschan = BASE_CHAN_TO_TLS(chan);
  size_t cell_network_size;

  tor_assert(tlschan);
  tor_assert(tlschan->conn);

  cell_network_size = get_cell_network_size(tlschan->conn->wide_circ_ids);
  outbuf_len = connection_get_outbuf_len(TO_CONN(tlschan->conn));
  /* Get the number of cells */
  n = CEIL_DIV(OR_CONN_HIGHWATER - outbuf_len, cell_network_size);
  if (n < 0) n = 0;

  return (int)n;
}
```