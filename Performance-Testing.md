# gRPC to gRPC - Bidirectional streaming

Objective of this performance testing is to observe how well flogo-microgateway proxies a gRPC endpoint using a general purpose VM.

Following are the key performance metrics captured, when 500 concurent gRPC clients stream messages (send & receive from gRPC echo server) through flogo-microgateway running in a EC2 instance:

### Results:

<table style="height: 223px;" width="512">
<tbody>
<tr>
<td style="width: 127.75px;" rowspan="2"><strong>Sample No.</strong></td>
<td style="width: 127.75px;" rowspan="2"><strong>Test Duration(Sec)</strong></td>
<td style="width: 127.75px;" colspan="2"><strong>Throughput</strong></td>
<td style="width: 127.75px;" rowspan="2"><strong>Average Response Time(ms)</strong></td>
</tr>
<tr>
<td style="width: 127.75px;"><strong>Messages Processed/Sec</strong></td>
<td style="width: 127.75px;"><strong>Kilo Bytes Processed/Sec</strong></td>
</tr>
<tr>
<td style="width: 127.75px;">1</td>
<td style="width: 127.75px;">1800</td>
<td style="width: 127.75px;">93,905</td>
<td style="width: 127.75px;">3005</td>
<td style="width: 127.75px;">7.70</td>
</tr>
<tr>
<td style="width: 127.75px;">2</td>
<td style="width: 127.75px;">1800</td>
<td style="width: 127.75px;">94,170</td>
<td style="width: 127.75px;">3013</td>
<td style="width: 127.75px;">7.34</td>
</tr>
<tr>
<td style="width: 127.75px;">3</td>
<td style="width: 127.75px;">1800</td>
<td style="width: 127.75px;">94,156</td>
<td style="width: 127.75px;">3013</td>
<td style="width: 127.75px;">7.31</td>
</tr>
<tr>
<td style="width: 127.75px;">4</td>
<td style="width: 127.75px;">1800</td>
<td style="width: 127.75px;">93,957</td>
<td style="width: 127.75px;">3007</td>
<td style="width: 127.75px;">7.62</td>
</tr>
<tr>
<td style="width: 127.75px;">5</td>
<td style="width: 127.75px;">1800</td>
<td style="width: 127.75px;">94,169</td>
<td style="width: 127.75px;">3013</td>
<td style="width: 127.75px;">7.31</td>
</tr>
<tr>
<td style="width: 127.75px;">6</td>
<td style="width: 127.75px;">1800</td>
<td style="width: 127.75px;">94,202</td>
<td style="width: 127.75px;">3014</td>
<td style="width: 127.75px;">7.19</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>

_EC2 instance specification: t3.medium(Variable ECUs, 2 vCPUs, 2.5 GHz, Intel Skylake P-8175, 4 GiB memory, EBS only)._


* **Test Duration:** Total test time in Seconds.
 * **Throughput (Messages Processed/Sec):** Number of messages(Upstream + Downstream) transferred per second through the gateway.
 * **Throughput (Kilo Bytes Processed/Sec):** Number of bytes(Upstream + Downstream) transferred per second through the gateway in Kilo values.
* **Average Response Time(ms):** Average of message `round trip` time. `round trip` - time taken for a message to travel from client -> gateway -> server -> gateway -> back to the client. Captured in Milliseconds.

### Response Time and Transactions per second graph:

The below graph plots the Moving Average values of Response Time and Transactions per second with respect to time.

<img src="https://github.com/ykalidin/grpc-performance/blob/chore-add-moving-average/docs/TimeGraph.png" width="1400" height="300" />

### CPU Utilization Graph:

<img src="https://github.com/ykalidin/grpc-performance/blob/chore-add-moving-average/docs/CPU.png" width="1400" height="300" />

### Memory Utilization Graph:

<img src="https://github.com/ykalidin/grpc-performance/blob/chore-add-moving-average/docs/MEM.png" width="1400" height="300" />


### Setup:
![](https://github.com/project-flogo/grpc/blob/chore-grpc-performance-report/docs/setup.png)

Test set up consists of 3 programs (Test-Runner, Gateway & gRPC-Echo-Server) running on a single EC2 instance.
* Test-Runner -> It is a go based application which simulates 1000 gRPC clients & captures required statistics.
* Gateway -> It's a [Grpc-Bidirectional Streaming Example](https://github.com/project-flogo/grpc/tree/master/examples/api/grpc-to-grpc#5-testing-bulkusersbidirectional-streaming-method) based microgateway
* gRPC-Echo-Server ->The light weight gRPC Echo Server which reads message object from incoming stream and writes the same on to outgoing stream.

The detailed setup for the test is given at [gRPC Performance example](https://github.com/ykalidin/grpc-performance/blob/chore-add-moving-average/README.md)

During the test, Test-Runner application instantiates 500 gRPC clients with 20ms wait time between 2 consecutive instantiations. Each gRPC-Client establishes connection with microgateway (acts as proxy for gRPC-Echo-Server). And then starts sending & receiving messages simultaneously with 10ms wait time between 2 consecutive message sends. Message payload holds the origin timestamp and its size is 32 bytes. The message payload timestamp will be used by Test-Runner to calculate round trip time when it reaches back to the Client (message path: Client -> Microgateway -> Echo Server -> Gateway -> Client).
Test-runner application captures all messages with time stamps and calculates average round trip time (also referred as response time).