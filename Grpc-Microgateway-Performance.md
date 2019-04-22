# gRPC to gRPC- Bidirectional Streaming

Objective of this performance testing is to observe how well flogo-microgateway proxies a gRPC request using a general purpose VM. The results captured while running the Microgateway in EC2 instance are given below:

### Results:

| Test Duration(Sec)  | Total Messages Transferred |Total MegaBytes(MB) Transferred | Transactions/Sec | Bytes/Sec | Average Response Time(ns) |
| ------------- | ------------- |------------- | ------------- | ------------- |------------- |
| 1800  | 11,77,32,940  | 3767  |    65,407  |  2093K | 8188692 |
| 1800  | 11,77,50,866  | 3768  |	65,417  |  2093K | 8140357 |
| 1800  | 11,76,95,536  | 3766  |	65,386  |  2092K | 8368201 |
| 1800  | 11,77,36,920  | 3768  |    65,409	|  2093K | 8282428 |
| 1800  | 11,78,17,030  | 3770  |    65,454  |  2095K | 7815134 |

Here MB is in Decimal Standard,which means 1MB = 10^6 Bytes.

_The EC2 instance used is t3.medium(Variable ECUs, 2 vCPUs, 2.5 GHz, Intel Skylake P-8175, 4 GiB memory, EBS only)._


* **Test Duration:** Total Test time in Seconds.
* **Total Messages Transferred:** Total Number of Messages transferred through Gateway.
* **Total Bytes Transferred:** Total Number of Bytes transferred through Gateway.
* **Messages/Sec:** Total Number of Messages transferred per second through gateway.
* **Bytes/Sec:** Total Number of Bytes transferred per second through Gateway. 
* **Average Response Time(ns):** The Average Response Time taken for a message to travel from Client->Gateway->Server and Server->Gateway→Client. The time is calculated in Nanosecond.

Note: The number of Clients are 1000, Time between Connections is 20 ms and Time between Messages for each client is 30 ms.
The Message size is 32 Bytes. These parameters are kept constant throughout the test.
Around 79% of CPU is utilized during the test.

### Setup:
![](https://github.com/project-flogo/grpc/blob/chore-grpc-performance-report/examples/api/grpc-to-grpc/setup.png)

Test set up consist of 3 programs (Test-Runner, Gateway & gRPC-Echo-Server) running on single EC2 instance.
* Test-Runner -> It is a go based application which simulates 1000 gRPC clients & captures required statistics.
* Gateway -> Its a [Grpc-Bidirectional Streaming Example](https://github.com/project-flogo/grpc/tree/master/examples/api/grpc-to-grpc#5-testing-bulkusersbidirectional-streaming-method) based microgateway
* gRPC-Echo-Server ->The light weight gRPC Echo Server which reads message object from incoming stream and writes the same on to outgoing stream.

During the test, Test-Runner application instantiates 1000 gRPC clients with 20ms wait time between 2 consecutive instantiations. Each gRPC-Client establishes connection with microgateway (acts as proxy for gRPC-Echo-Server). And then starts sending & receiving messages simultaneously with 30ms wait time between 2 consecutive message sends. Message payload holds origin timestamp, which will be used by Test-Runner to calculate round trip time when it reaches back to the Client (message path: Client -> Microgateway -> Echo Server -> Gateway -> Client)
test-runner application captures all messages with time stamps and calculates average round trip time (also referred as response time)