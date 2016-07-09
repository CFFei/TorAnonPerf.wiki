# Experiment 1
1. [ ] The number of pending channels.
2. [ ] The number of cells queued in first_active_channels.
3. [ ] The number of cells writable in first_active_channels.

## The number of active circuits

Using TorPS to process Tor consensuses and descriptors. This is done with the following command:

```bash
python pathsim.py process --start_year 2016 --start_month 5 --end_year 2016 --end_month 6 --in_dir in --out_dir out --initial_descriptor_dir in/server-descriptors-2016-05
```
	
This process requires lots of data and metrics from Tor. Be prepared to wait for the following downloads to complete.

```bash
wget https://collector.torproject.org/archive/relay-descriptors/server-descriptors/server-descriptors-2016-05.tar.xz
tar xaf server-descriptors-2016-05.tar.xz
wget https://collector.torproject.org/archive/relay-descriptors/consensuses/consensuses-2016-05.tar.xz
tar xaf consensuses-2016-05.tar.xz
```

### Process related command

|Command|Descriptor|
|---|---|
|Process| Process Tor consensuses and descriptors.|
|--start_year|year in which to begin processing.|
|--start_month|month in which to begin processing.|
|--end_year|year in which to end processing.|
|--end_month|month in which to end processing.|
|--in_dir|directory in which to input consensus and descriptor directories are located.|
|--out_dir|directory in which to locate output network state files|
|--fat|Output the fat representation instead of TorPS classes, which TorPS cannot use for simulation.|
|--initial_descriptor_dir|directory containing descriptors to initialize consensus processing. needed to provide first consensuses in a month with descriptors only contained in archive from previous month. If omitted, first 24 hours of network state files will likely omit relays due to missing descriptors.|


### Simulate related command

|Command|Descriptor|
|---|---|
|simulate|do simulated path selections.|
|--nsf_dir|default='out/network-state-files', stores the network state files to use.|
|--num_samples|number of simulations to execute.|
|--trace_file|default='in/user2-processed.traces.pickle', name of files containing the user traces.|
|--user_model|user model to build out of traces, with standard trace file one of *"facebook", "gmailgchat", "gcalgdocs", "websearch", "irc", "bittorrent", "typical", "best", "worst", "simple=[seconds/request]"*|
|--output_class|class implementing callbacks on circuit and stream creation.|
|--format|argument sent to output_class|

## Process consensus and descriptor

> the number of circuit?

