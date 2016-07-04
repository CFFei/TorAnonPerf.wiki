> Relay scheduling system.

Write scheduling works by keeping track of which channels can accept cells, and have cells to write. From the scheduler's perspectie, a channel can eb in four possible states:

1. Not open for writes, no cells to send (`SCHED_CHAN_IDLE`)
2. Open foro writes, no cells to send (`SCHED_CHAN_WAITING_FOR_CELLS`)
3. Not open for writes, cells to send (`SCHED_CHAN_WAITING_TO_WRITE`)
4. Open for writes, cells to send (`SCHED_CHAN_PENDING`)


| State | Write | Send |
|------|------|------|
| 1 | 0 | 0 |
| 2 | 0 | 1 |
| 3 | 1 | 0 |
| 4 | 1 | 1 |

The shceudler only runs on open-for-writes/has-cells channels and is the only path for those to transition to other states. The scheduler_run() function gives us the opprotunity to do scheudling work, and is called from other scheduler functions whenever a state transition occurs, and periodically from the main event loop.

```c
/*determine when to start writing*/
int connection_or_flushed_some(or_connection *conn){
  size_t datalen;
  /*the channel will want to update its estimated queue size*/
  channel_update_xmit_queue_size(TLS_CHAN_TO_BASE(conn->chan));
  /*if we are under the low water mark, add cells until we are just over the high water mark*/
  datalen = connection_get_outbuf_len(TO_CONN(conn));
  if(datalen < OR_CONN_LOWWATER){
    /*let the scheduler know*/
    scheduler_channel_wants_writes(TLS_CHAN_TO_BASE(conn->chan));
  }
  return 0;
}
```


```c
int connection_or_write_cell_to_buff(const cell_t *cell, or_connection_t *conn){
  packet_cell_t networkcell;
  size_t cell_network_size = get_cell_network_size(conn->wide_circ_ids);
  tor_assert(cell);
  tor_assert(conn);
  cell_pack(&networkcell, cell, conn->wide_cir_ids);/*wide_cir_ids*/
  connection_write_to_buf(networkcell.body, cell_network_size, To_CONN(conn));
  if(conn->chan){
    channel_timestamp_active(TLS_CHAN_TO_BASE(conn->chan));
  }
  if(conn->base_.state == OR_CONN_STATE_OR_HANDSHAKING_V3){
    or_handshake_state_record_cell(conn, conn->handshake_state, cell, 0);
  }
}
```
