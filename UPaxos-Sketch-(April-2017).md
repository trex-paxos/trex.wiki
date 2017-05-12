
### UPaxos Sketch

As at April 2017 there is a proof-of-concept sketch of implementing "[Unbounded Pipelining in Dynamically Reconfigurable Paxos Cluster (UPaxos)](http://tessanddave.com/paxos-reconf-902f8b7.pdf)" tagged as "sketch040417". 

UPaxos reconfigurations are discussed in the blog post [UPaxos: Unbounded Paxos Reconfigurations](https://simbo1905.wordpress.com/2016/12/16/upaxos-unbounded-paxos-reconfigurations/) and the follow up post [Paxos Voting Weights](https://simbo1905.wordpress.com/2017/03/16/paxos-voting-weights/#more-5429). The only change required to the core paxos library was to add an "era" integer to the `BallotNumber` in [commit 5ca7d39](https://github.com/trex-paxos/trex/commit/5ca7d39d583aaf3287d3d68ff963fedfcf6e5afe). A user of the library can choose to ignore the new era field and do traditional Paxos reconfigurations. 

The key files in the sketch are [UPaxos.scala](https://github.com/trex-paxos/trex/blob/sketch040417/core/src/main/scala/com/github/trex_paxos/core/UPaxos.scala) and the (totally fugly) [UPaxosPrototypeSpec.scala](https://github.com/trex-paxos/trex/blob/sketch040417/core/src/it/scala/com/github/trex_paxos/core/UPaxosPrototypeSpec.scala). 

When a `ClusterCommandValue` is committed it defines a new era and the leader enters the overlap mode. It partitions the cluster into two sets by ascending node number. To the first Set it sends a `Prepare` message for the new era. To the second Set it to sends any further `ClientCommandValue`s and runs the algorithm as normal. Only once it has seen enough prepare acks it updates its leader epoch `BallotNumber` to the new era and exits the overlap mode. That new ballot number will be use on any further `Accept` messages that will be sent to all nodes.  

The UPaxos trait in the first file handles counting the votes in the leader overlap mode. The state to track the processing of the new era `Prepare` message during the leader overlap mode is held in the `var uPaxosContext: Option[UPaxosContext]` member variable. 

The test method `should perform UPaxos reconfiguration` first calls a method `threeNodesSteadyState` which passes messages in-memory to a 3 node cluster to get them to committed a single client command. The message sequence the test validates is similar to those shown in this diagram: 

![Paxos Stead State](https://simbo1905.files.wordpress.com/2016/11/leader12.png)

That test logic is copied from the pre-existing tests so it isn't particularly interesting. The test then goes on to send a `ClusterCommandValue` with a new cluster to the leader. It then passes the resulting messages in-memory validating the happy path UPaxos logic to run the leader overlap mode and the leader casting vote. That sequence of messages is similar to those shown in this diagram: 

![Leader Overlap & Casting Vote](https://simbo1905.files.wordpress.com/2016/11/leader23.png)

The big win found in this sketch is that no overlap logic needs to be put into the core library. Rather when a new cluster configuration is known to be fixed the leader can put in place a message filter which runs the overlap mode and which reroutes any further client command `Accept` messages to the correct group of nodes. Since this is effectively hiding messages from the core library logic, which is equivalent to dropping messages, it is a low-risk enhancement in terms of safety. 

The message routing logic in the `TestUPaxosActor` is a horrific hack. I plan to implement that logic as two PartialFunctions chained together using `orElse`. The first PF can match on whether the node is a leader in the overlap state and do that logic. The second PF can run the unmodified algorithm. The first PF can then explicitly invoke the second PF for any messages that are not part of the overlap dance.  

The sketch doesn't cover the unhappy path nor the obvious optimization of speculatively transmitting any new client command values to the `Prepare` Set. It also does not cover buffering any further reconfiguration commands until it has run the overlap mode to completion. Nothing complex is required for the unhappy paths other than tests to check that a leader in the overlap mode notices when it is no longer the leader to then revert to being a `Follower`. 