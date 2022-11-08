
Here we present the performance results we obtained from running the microbenchmarks-async benchmark.
For this test, we used 150 clients performing 60 concurrent requests.

The system was tested using 5 machines connected locally on LAN with the following specs:

* 2x AMD EPYC 7272 12 Core 2.9 GHz with SMT enabled.
* 256 GB DDR4 RAM
* A 256 GB NVME SSD
* Ubuntu 20.04

We assigned 4 machines to run as replicas and the last machine to run as a client machine, which will host all of the clients.

## The results we obtained were as follows:

### Operations per second:
![ops_per_second](https://user-images.githubusercontent.com/4153112/200622571-e09c4d6a-9cc0-42dc-8a43-d1239b6d71b9.png)

### Batch Size
![batch_size](https://user-images.githubusercontent.com/4153112/200622617-08f21f74-6662-4e60-8986-cd7c4989da94.png)


