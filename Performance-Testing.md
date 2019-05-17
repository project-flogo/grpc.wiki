# gRPC to gRPC - Bidirectional streaming

The objective of this performance testing is to observe how well `flogo-microgateway` proxies a gRPC endpoint using a general purpose EC2 instance.

Following are the key performance metrics captured for `flogo-microgateway`, when 500 concurent gRPC clients stream messages (send & receive) through the `flogo-microgateway` running on a EC2 instance - _t3.medium(Variable ECUs, 2 vCPUs, 2.5 GHz, Intel Skylake P-8175, 4 GiB memory, EBS only)_. Here `flogo-microgateway` is a bidirectional gRPC proxy gateway with no policies attached and it is fronting a gRPC echo server.

### Results:

<table style="height: 223px;" width="512">
<tbody>
<tr>
<td style="width: 127.75px;" rowspan="2"><strong>Test Sample#</strong></td>
<td style="width: 127.75px;" rowspan="2"><strong>Test Duration (Sec)</strong></td>
<td style="width: 127.75px;" colspan="2"><strong>Throughput</strong></td>
<td style="width: 127.75px;" rowspan="2"><strong>Average Response Time (ms)</strong></td>
</tr>
<tr>
<td style="width: 127.75px;"><strong>Messages Processed / Sec</strong></td>
<td style="width: 127.75px;"><strong>Kilobytes Processed / Sec</strong></td>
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

* **Test Duration:** Total test duration in Seconds.
 * **Throughput (Messages Processed/Sec):** Number of messages(Upstream + Downstream) transferred through the gateway per Second.
 * **Throughput (Kilo Bytes Processed/Sec):** Amount of data in Kilobytes(Upstream + Downstream) transferred through the gateway per second.
* **Average Response Time (ms):** Average of message `round trip` times in Milliseconds. `round trip` is the time taken for a message to travel from a client -> gateway -> echo server -> gateway -> back to the client.

### Charts 
Following charts shows various metrics plotted over a time period of 30 minutes test duration for the `Test Sample# 1`. 

#### Average Response Time

<img src="https://github.com/project-flogo/grpc/blob/chore-grpc-performance/examples/api/bidi-proxy-gw/docs/responseTime.png" width="1400" height="300" />

#### Messages per Second

<img src="https://github.com/project-flogo/grpc/blob/chore-grpc-performance/examples/api/bidi-proxy-gw/docs/TPS.png" width="1400" height="300" />

#### CPU Utilization

<img src="https://github.com/project-flogo/grpc/blob/chore-grpc-performance/examples/api/bidi-proxy-gw/docs/CPU.png" width="1400" height="300" />

#### Memory Utilization

<img src="https://github.com/project-flogo/grpc/blob/chore-grpc-performance/examples/api/bidi-proxy-gw/docs/MEM.png" width="1400" height="300" />


### Setup:

This test is based on [gPRC bidirectional proxy gateway example](https://github.com/project-flogo/grpc/blob/chore-grpc-performance/examples/api/bidi-proxy-gw/README.md). Below diagram describes how various components are being placed & connected each other for the test:

![](https://github.com/project-flogo/grpc/blob/chore-grpc-performance/examples/api/bidi-proxy-gw/docs/setup.png)

The test set up consists of 3 components (Test-Runner, flogo-microgateway & gRPC-Echo-Server) running on a single EC2 instance.
* Test-Runner -> `go` based application which simulates 500 gRPC clients & captures statistics.
* flogo-microgateway -> gRPC-Bidirectional proxy gateway with no policies attached.
* gRPC-Echo-Server ->  `go` based light weight gRPC echo server which reads message object from the incoming stream and writes the same on to the outgoing stream.

During the test, Test-Runner application instantiates 500 gRPC clients with 20ms wait time between 2 consecutive instantiations. Each gRPC-Client establishes connection with `flogo-microgateway` (which is fronting gRPC-Echo-Server) and starts sending & receiving messages simultaneously with 10ms wait time between 2 consecutive message sends. 
Thus each message gets created at the client, traverse through the flogo-microgateway, reaches echo-server and back to the client (path: Client -> flogo-microgateway -> gRPC-Echo-Server -> flogo-microgateway -> Client). While traversing each message carries origin timestamp as a payload (of 32 bytes), the same timestamp is used by Test-Runner to calculated the message round trip time (also referred as response time) when it reached back to the client.