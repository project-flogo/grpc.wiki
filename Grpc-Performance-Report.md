# gRPC to gRPC- Bidirectional Streaming

This page shows the performance report of the gRPC-to-gRPC Microgateway based on the [Grpc-Bidirectional Streaming](https://github.com/project-flogo/grpc/tree/master/examples/api/grpc-to-grpc#5-testing-bulkusersbidirectional-streaming-method) example. A Client , gateway and Simple echo server are used for the test. All running in the same machine. The test is carried out in Amazon EC2 Instance.

The results of the test can be seen below:

### Results:

| Test Duration(Sec)  | Total Messages Transferred |Total Bytes Transferred | Transactions/Sec | Bytes/Sec | Average Response Time(Ns) |
| ------------- | ------------- |------------- | ------------- | ------------- |------------- |
| 1800  | 117732940  | 3767454080  |    65,407  |  2093K | 8188692 |
| 1800  | 117750866  | 3768027712  |	65,417  |  2093K | 8140357 |
| 1800  | 117695536  | 3766257152  |	65,386  |  2092K | 8368201 |
| 1800  | 117736920  | 3767581440  |    65,409	|  2093K | 8282428 |
| 1800  | 117817030  | 3770144960  |    65,454  |  2095K | 7815134 |

_The EC2 instance used is t3.medium(Variable ECUs, 2 vCPUs, 2.5 GHz, Intel Skylake P-8175, 4 GiB memory, EBS only)._

* **Test Duration:** Total Test time in Seconds.
* **Total Messages Transferred:** Total Number of Messages transferred through Gateway.
* **Total Bytes Transferred:** Total Number of Bytes transferred through Gateway.
* **Messages/Sec:** Total Number of Messages transferred per second through gateway.
* **Bytes/Sec:** Total Number of Bytes transferred per second through Gateway. 
* **Average Response Time(Ns):** The Average Response Time taken for a message to travel from Client->Gateway->Server and Server->Gateway→Client. The time is calculated in Nanosecond.

Note: The number of Clients are 1000, Time between Connections is 20 Ms and Time between Messages for each client is 30 Ms.
The Message size is 32 Bytes. These parameters are kept constant throughout the test.
Around 79% of CPU is utilized during the test.

### Setup:
![](https://github.com/project-flogo/grpc/blob/chore-grpc-performance-report/examples/api/grpc-to-grpc/setup.png)

The test has a gRPC server, Gateway and gRPC Client. 1000 Client connections are used for the above test. Each client hits the gRPC Bulkusers method and sends a message to the server through gateway(Client->Gateway->Server). The back-end is a simple echo server which receives the message and then sends the message to the client (Server->Gateway→Client). Thus the messages are sent from client to server and server to client through gateway. The Streaming is Bidirectional and the Messages sent and received from the client are same. 

The [Grpc-Bidirectional Streaming Example](https://github.com/project-flogo/grpc/tree/master/examples/api/grpc-to-grpc#5-testing-bulkusersbidirectional-streaming-method) is modified to capture the Average Response Time and Messages transferred through Microgateway.
Each Message is sent from Client->Gateway->Server and again the same is sent back from Server->Gateway->Client. The Timestamp when the message is sent and the timestamp after the travel i.e, when it reaches the Client is recorded.The difference between the Timestamp gives the Response time of that Message.The same is calculated for all data and the Average response time is published.
Also the Number of Messages sent from and received to the client are determined and published as total number of messages transferred.