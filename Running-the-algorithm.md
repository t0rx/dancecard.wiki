Running the algorithm
=====================

The simplest way is to download the source and run `./dancecard.py`. Alternatively, you can run as a Docker image with `docker run -it --rm t0rx/dancecard` (or `docker run -it --rm t0rx/rpi-dancecard` if you're on a Raspberry Pi).

The scenario to be calculated is controlled through a few command-line arguments:
* `--cars` sets the number of cars
* `--sessions` sets the number of driving sessions in the dance card
* the number of people is currently assumed to be double the number of cars

The algorithm outputs new high-scoring dancecards, and also a running total of key stats if you add the `--output-stats` option:
* number of iterations
* best score
* population mean
* population standard deviation

The strategy to use may be selected with the `--strategy` argument - see [Supported-strategies](Supported-strategies) for more information.

The process may also be run as a worker in a distributed calculation - see [distributing-computation](distributing-computation) for more details on this.