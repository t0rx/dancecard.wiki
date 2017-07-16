Dancecard currently supports a very basic form of distributing the calculations:
* You can run a process in "worker" mode, which will listed for instructions to run a scenario, and publish back updates
* MQTT is used for coordination.
* Workers can only run one scenario at a time, but this can be stopped mid-execution.
* Starting and stopping runs can be performed with the "start" and "stop" sub-commands of dancecard.py.
* Workers are assigned a pseudo-unique ID beginning with "N-".

MQTT topic structure
--------------------

As a command-line argument, as well as the MQTT host, you can specify a root topic (which defaults to "dancecard").  Different root topics may be used to partition workers into different groups.

The structure underneath the root topic is:
* root-topic
   * control
      * active_scenario: either an empty map or a map defining the scenario parameters (#cars, #people, #sessions) as well as a unique session ID.  Setting this to {} will halt worker execution.
   * nodeID1
      * scenario: details of the current scenario in a YAML map.
      * settings: details of the settings for the strategy being used, in a YAML map.
      * best: the best dancecard found so far and its associated score
      * stats: running stats about the number of iterations, mean and standard deviation of the current population scores.

A note on QOS - messages are mainly published with QOS1, which means they will persist after the worker dies.  Over time, these will add up so we may need to find a mechanism to clean them up.


TODO
----

* Status command to show what's going on across all the worker nodes.
* Ability for nodes to export their top candidates and import from other nodes on a regular basis.
* Clean-up of old nodes.