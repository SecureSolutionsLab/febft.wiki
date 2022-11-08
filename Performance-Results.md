
Here we present the performance results we obtained from running the microbenchmarks-async benchmark.
For this test, we used 150 clients performing 60 concurrent requests.

The system was tested using 5 machines connected locally on LAN with the following specs:

* 2x AMD EPYC 7272 12 Core 2.9 GHz with SMT enabled.
* 256 GB DDR4 RAM
* A 256 GB NVME SSD
* Ubuntu 20.04

We assigned 4 machines to run as replicas and the last machine to run as a client machine, which will host all of the clients.

# Results

## Performance:

### Operations per second:
![ops_per_second](https://user-images.githubusercontent.com/4153112/200622571-e09c4d6a-9cc0-42dc-8a43-d1239b6d71b9.png)

The 95th percentile average of operations per second (in order to ignore the initial measurement and other issues unrelated to the protocol) is of 121914 operations per second. The average is of 111000.

### Batch Size
![batch_size](https://user-images.githubusercontent.

## CPU Usage:

### CPU Usage in replicas:

![cpu_usage_0](https://user-images.githubusercontent.com/4153112/200629688-ca6c89fe-d35b-4d88-b4b7-1b821c72b174.png)
com/4153112/200622617-08f21f74-6662-4e60-8986-cd7c4989da94.png)

As is visible in the graph the CPU usage is quite low, excluding the 1 thread which is constantly at 100%. This is because of the proposer and the way that it functions, since it does not perform any waiting for requests in the client pool since we want to propose the batch it is currently working on as soon as the consensus is ready for it. If we were waiting for messages from clients, we could reach a situation where no client messages meant that even if we already have a batch ready, the proposer wouldn't propose it because it was stuck waiting for requests from the clients. We didn't want to introduce a lot of sleeps since we wanted to keep the latency of batch proposing as short as possible.


