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