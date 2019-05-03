# gRPC to gRPC - Bidirectional streaming

Objective of this performance testing is to observe how well flogo-microgateway proxies a gRPC endpoint using a general purpose VM.

Following are the key performance metrics captured, when 1000 concurent gRPC clients stream messages (send & receive from gRPC echo server) through flogo-microgateway running in a EC2 instance:

### Results:

<table style="height: 223px;" width="512">
<tbody>
<tr>
<td style="width: 127.75px;" rowspan="2"><strong>Sample No.</strong></td>
<td style="width: 127.75px;" rowspan="2"><strong>Test Duration(Sec)</strong></td>
<td style="width: 127.75px;" colspan="2"><strong>Throughput</strong></td>
<td style="width: 127.75px;" rowspan="2"><strong>Average Response Time(ns)</strong></td>
</tr>
<tr>
<td style="width: 127.75px;"><strong>Messages Processed/Sec</strong></td>
<td style="width: 127.75px;"><strong>Kilo Bytes Processed/Sec</strong></td>
</tr>
<tr>
<td style="width: 127.75px;">1</td>
<td style="width: 127.75px;">1800</td>
<td style="width: 127.75px;">65,847</td>
<td style="width: 127.75px;">2107</td>
<td style="width: 127.75px;">54,13,402</td>
</tr>
<tr>
<td style="width: 127.75px;">2</td>
<td style="width: 127.75px;">1800</td>
<td style="width: 127.75px;">65,829</td>
<td style="width: 127.75px;">2107</td>
<td style="width: 127.75px;">53,34,842</td>
</tr>
<tr>
<td style="width: 127.75px;">3</td>
<td style="width: 127.75px;">1800</td>
<td style="width: 127.75px;">65,820</td>
<td style="width: 127.75px;">2106</td>
<td style="width: 127.75px;">53,53,679</td>
</tr>
<tr>
<td style="width: 127.75px;">4</td>
<td style="width: 127.75px;">1800</td>
<td style="width: 127.75px;">65,780</td>
<td style="width: 127.75px;">2105</td>
<td style="width: 127.75px;">54,47,949</td>
</tr>
<tr>
<td style="width: 127.75px;">5</td>
<td style="width: 127.75px;">1800</td>
<td style="width: 127.75px;">65,808</td>
<td style="width: 127.75px;">2106</td>
<td style="width: 127.75px;">54,31,624</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>

_EC2 instance specification: t3.medium(Variable ECUs, 2 vCPUs, 2.5 GHz, Intel Skylake P-8175, 4 GiB memory, EBS only)._


* **Test Duration:** Total test time in Seconds.
 * **Throughput (Messages Processed/Sec):** Number of messages(Upstream + Downstream) transferred per second through the gateway.
 * **Throughput (Kilo Bytes Processed/Sec):** Number of bytes(Upstream + Downstream) transferred per second through the gateway in Kilo values.
* **Average Response Time(ns):** Average of message `round trip` time. `round trip` - time taken for a message to travel from client -> gateway -> server -> gateway -> back to the client.


### Memory and CPU Utilization Graph:

<img src="https://github.com/project-flogo/grpc/blob/chore-grpc-performance-report/docs/Graph.png" width="1400" height="300" />
The test starts from the 2nd Minute and ends in the 32nd Minute.The total test duration is 30 Minutes.

An average of 50% of CPU is utilized. The memory utilization is around 4%. 

### Setup:
![](https://github.com/project-flogo/grpc/blob/chore-grpc-performance-report/docs/setup.png)

Test set up consists of 3 programs (Test-Runner and gRPC-Echo-Server running in EC2 Instance 1 and the Gateway running in EC2 instance 2)
* Test-Runner -> It is a go based application which simulates 1000 gRPC clients & captures required statistics.
* Gateway -> It's a [Grpc-Bidirectional Streaming Example](https://github.com/project-flogo/grpc/tree/master/examples/api/grpc-to-grpc#5-testing-bulkusersbidirectional-streaming-method) based microgateway
* gRPC-Echo-Server ->The light weight gRPC Echo Server which reads message object from incoming stream and writes the same on to outgoing stream.

During the test, Test-Runner application instantiates 1000 gRPC clients with 20ms wait time between 2 consecutive instantiations. Each gRPC-Client establishes connection with microgateway (acts as proxy for gRPC-Echo-Server). And then starts sending & receiving messages simultaneously with 30ms wait time between 2 consecutive message sends. Message payload holds the origin timestamp and its size is 32 bytes. The message payload timestamp will be used by Test-Runner to calculate round trip time when it reaches back to the Client (message path: Client -> Microgateway -> Echo Server -> Gateway -> Client).
Test-runner application captures all messages with time stamps and calculates average round trip time (also referred as response time).