Running the algorithm
=====================

The simplest way is to download the source and run ./dancecard.py. Alternatively, you can run as a Docker image with docker run -it --rm t0rx/dancecard (or docker run -it --rm t0rx/rpi-dancecard if you're on a Raspberry Pi).

The algorithm outputs new high-scoring dancecards, and also a running total of key stats if you add the --output-stats option:
* number of iterations
* best score
* population mean
* population standard deviation

The process may also be run as a worker in a distributed calculation - see [distributing-computation](distributing-computation) for more details on this.