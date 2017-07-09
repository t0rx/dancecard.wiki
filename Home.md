Welcome to the dancecard wiki!


Thoughts on distributing the computation
----------------------------------------

* Ability to add new nodes without serious configuration, and also without restarting existing nodes
* Use MQTT for communication
* Ability to have multiple scenarios running at one time, so need to specify which scenario the node is contributing to, and also segregate the comms in MQTT (even with the same broker)
* Nodes do not have to be running the same strategy.  In fact, it may be advantageous if they don't.
* Nodes publish on a regular basis their top n candidates, which other nodes may then choose to integrate with their populations.
* Design comms as peer-to-peer rather than having a master controller coordinating all comms.
* How to abandon a scenario?