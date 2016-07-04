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

![User model stream activity](./torps user model stream activity.png)

> These models are limited and somewhat artificial. They may allow for good estimates of the probability distribution on number of path compromises for a given user in a given period.

### Tor client model
TorPS mimics the behavior of Tor client software fro creating exit circuits, taking into account features significant to path selection, such as bandwidth weighting, relay hibernation, guard selection and rotation, exit policies, family and /16-subnet conflicts, and DNS resolution.
### Internet Map
TorPS construct a detailed internet map in order to evaluate the security of circuits produced by TorPS against a network adversary that can observe or control pics of the network infrastructure. This map, combined with path inference algorithms, allows TorPS to identify the autonomous systems (ASes) and internet exchange points (IXPs) traversed by simulated Tor users.

1. When considering autonomous systems as adversaries, those with the capability to de-anonymize Tor traffic are those which exist upon the AS path between the client and guard as well as between the exit and destination.
2. TorPS also consider IXPs as another network administrative domain which could compromise Tor circuits.