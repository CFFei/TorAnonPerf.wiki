## Tor Path Simulator
### Tor network model
TorPS uses data from [Tor Metrics](https://metrics.torproject.org/) to model the past states of the Tor network.
### User Model
TorPS provides five models of Tor network use,  which each consist of a sequence of Tor streams and the times at which they occur.

1. **Typical.** This model uses four races consisting of:
	- Gmail/Google Chat
	- Google Calendar/Docs
	- Facebook
	- web search activity
2. **IRC.** This model uses the trace of a single IRC session and plays the trace sequentially from 8 a.m. to 5 p.m., a total of 27 times each day.
3. **BitTorrent.** This model consists of activity during the download of a single file.
4. **WorstPort.** This model modifies the **Typical** model by replacing the port numbers with 6523, which is a pro used by the gobby editor.
5. **BestPort.** This model modifies the **Typical** model by replacing the port numbers with the HTTPS port 443.

![User model stream activity](./torps user model stream activity.pdf)