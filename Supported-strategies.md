There are currently two strategies supported:
* random search simply generates a completely random dance card and keeps track of the best one so far
* incremental genetic uses a form of genetic algorithm where parents are selected, bred and the offspring replace weak candidates in the population incrementally rather than using a generational approach

You can specify which strategy to use with the `--strategy` command-line option.

There are various parameters to tweak the strategies - use the `--help` option to get further information.
