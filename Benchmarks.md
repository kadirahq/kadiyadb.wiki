This article benchmarks different aspects of KadiraDB. For all benchmarks given below, database engine parameters are kept realistic as possible.

## Settings

For all benchmarks below, following configurations will be used otherwise mentioned.

| Option             | Default Value            | 
| ------------------ | ------------------------ | 
| Payload Size       | 16 bytes                 | 
| Payload Resolution | 1 minute                 | 
| Epoch Duration     | 1 hour                   | 
| Index Field Count  | 3 levels                 | 
| Index Field Length | 25 characters            | 
| Index Combinations | L1:N/100, L2:100, L3:100 | 
| In-Memory Epochs   | 5                        | 
| Writable Epochs    | 2                        | 

## Hardware

Benchmarks are run on Google cloud platform n1-highmem-2 (2 vCPUs, 13 GB memory) servers. Only a single cpu was used for the benchmark program (GOMAXPROCS = 1).

## Write Throughput

To test write throughput, 10 million data points were saved to the database. Written data are randomly generated and consists of approximately 1 million unique records.

### Results

* **Total Time**: 18 seconds
* **Throughput**: 538338 tps

## Read Throughput

To test write throughput, 10 million data points were saved to the database. Written data are randomly generated and consists of approximately 1 million unique records. Data is read from the database sequentially. A series of 30 data points are read at a time and the time range is also randomised.

### Results (writable epoch)

* **Total Time**: 60 seconds
* **Throughput**: 165520 tps

### Results (read only epoch)

* **Total Time**: - - seconds
* **Throughput**: - - - - - tps

For more details check the code used for this benchmark.
https://gist.github.com/mnmtanish/87de03dc5e81839b1396