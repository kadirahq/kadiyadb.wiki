KadiyaDB is a time series database designed for high write throughput and for fast reads for series of data items. KadiyaDB is a low level database which can be embedded into any Go program. An example use case for KadiyaDB is "KadiyaDB for Metrics" which stores time series of numeric metrics and provides client libraries for Go and NodeJS and user interfaces for database administrators.

## Disk Space Requirements

The most important detail about disk space requirement is that **KadiyaDB is designed to be used with SSD**. Database writes are done in random locations on the disk which does not perform well when done on spinning disks. As SSDs are becoming the de-facto storage medium for databases and as it supports write operations on random locations better, it has been chosen for KadiyaDB storage. All code optimisations are done only targeting SSDs.

Disk space is required for storing block data and index data. Block data is usually more significant to total storage requirement. On disk KadiyaDB consists of block files, index files and metadata files. Compared to block files and index files, storage space required for metadata files is negligible. Databases also have a retention option which controls how long the data is kept in the database. This can also be useful for controlling disk space requirements.

Database files are first divided into **epochs**. Being divided into epochs makes it possible to delete older epochs without affecting other database operations. Directory structure of a database will be similar to the one given below:

``` shell
❯ ls -lRh
total 0
drwxr-xr-x  4 user  group   136B Jul 27 17:44 test

./test:
total 8
drwxr-xr-x  11 user  group   374B Jul 27 17:44 epoch_1437998400000000000
-rw-r--r--   1 user  group    45B Jul 27 17:35 metadata

./test/epoch_1437998400000000000:
total 1771528
-rw-r--r--  1 user  group    25M Jul 27 17:44 index
-rw-r--r--  1 user  group    14B Jul 27 17:44 metadata
-rw-r--r--  1 user  group   120M Jul 27 17:44 seg_0
-rw-r--r--  1 user  group   120M Jul 27 17:44 seg_1
-rw-r--r--  1 user  group   120M Jul 27 17:44 seg_2
-rw-r--r--  1 user  group   120M Jul 27 17:44 seg_3
-rw-r--r--  1 user  group   120M Jul 27 17:44 seg_4
-rw-r--r--  1 user  group   120M Jul 27 17:44 seg_5
-rw-r--r--  1 user  group   120M Jul 27 17:44 seg_6
```

The above example is a test database created using "KadiyaDB for Metrics". This example shows a database with a single epoch. The epoch has one index file (25MB) and 7 segment files (120MB each). How disk space is allocated for these files are explained in later sections.

### Disk Space Required for Block Data

Total storage space for block storage can be calculated using payload size, number of records, time range and the resolution. The duration of an epoch can also affect the total storage cost. Total disk space required for a block can be calculated by:

``` 
record_size = payloads_per_record * payload_size
segment_size = records_per_segment * record_size
segment_count = ceil((record_count + PreallocThreshold)/segment_size)
block_size = segment_count * segment_size
```

Disk space allocation is done in segments therefore having a high number for **records per segment** parameter can lead to more unused space. Having a smaller number for **records per segment** is not suitable for databases with large number of segments because it increases the number of open file handlers. Segments are pre allocated when the available space for new records goes below **PreallocThresh** which is set to 1000 records by default.

With a good estimate on the number of different records is enough to predict the total disk space the database server will need. It can be calculated by:

``` 
total_size = block_size * (blocks_kept_by_retention + 1)
```

### Disk Space Required for Index Data

Index data requirements can't be calculated exactly because index fields are made with variable length strings. Index elements are encoded using protocol buffers and appended to a file. An uint32 header is also added which has the encoded data size. Index elements are stored in this protocol buffer format.

``` 
message Item {
  repeated string fields = 1;
  uint32 value = 2;
}
```

Following examples can be helpful to get a general idea about index space requirements.

| Number of fields | Average field size | Average Item size | Items per 25MB | 
| ---------------- | ------------------ | ----------------- | -------------- | 
| 0                | 10                 | 4 + 2 bytes       | 4,369,066      | 
| 1                | 10                 | 4 + 14 bytes      | 1,456,355      | 
| 1                | 50                 | 4 + 54 bytes      | 451,972        | 
| 10               | 10                 | 4 + 122 bytes     | 208,050        | 
| 10               | 50                 | 4 + 522 bytes     | 49,837         | 

Index files grow by **PreallocSize**, 25 MB by default when the remaining space goes below **PreallocThresh** which is set to 5MB by default.

## Main Memory Usage

KadiyaDB uses memory mapping in order to read and write data faster. When a database is loaded, a number of latest epochs will be loaded in read-write mode. When a request is received, older epochs will be loaded in read-only mode. The number of read-write and read-only epochs can be configured per database. Among these epoch types, read-write epochs use memory mapping to speed up operations and therefore they require more memory.

### Memory Required for Read-Write Epochs

The latest **MaxRWEpochs** number of epochs are considered read-write epochs where **MaxRWEpochs** is configurable. Only read-write epochs accept write operations. In most cases, most of the read operations are also sent to latest epochs. In order to respond faster, read-write epochs memory map block data. Index is also memory mapped in order to speed up writing index entries. Total memory requirement can be estimated by by:

``` 
total_memory = block_mmap_size + index_mmap_size + index_tree_size
```

These are the most significant facts affecting memory requirement. Both **block_mmap_size** and **index_mmap_size** are equal to the total size of files used for them. The **index_tree_size** is the in memory tree used to query the index. The worst case scenario is when all fields are unique with each index entry. If this happens the memory requirements would be similar to the following example. In real-world situations the index tree size will be significantly smaller than these numbers.

| Number of fields | Average field size | Number of index items | Index tree size | 
| ---------------- | ------------------ | --------------------- | --------------- | 
| 5                | 10                 | 0                     | 488             | 
| 5                | 10                 | 1                     | 2,216           | 
| 5                | 50                 | 1                     | 2,456           | 
| 5                | 50                 | 10                    | 16,104          | 
| 5                | 50                 | 10                    | 18,504          | 

### Memory Require for Read-Only Epochs

Older epochs are loaded in read-only mode. Read only epochs don't use memory mapping therefore the memory is only required for the in-memory index tree. The above table shows the maximum memory required for given parameters.

## Test Code

### In Memory Index

```
package main

import (
	"flag"
	"fmt"
	"os"
	"runtime"

	"github.com/elgs/gostrgen"
	"github.com/kadirahq/kadiyadb/index"
)

const (
	// FormatStr is used when printing test output
	FormatStr = "Chars: %2d | Fields: %3d, | Items: %6d | Size: %9d\n"
)

func main() {
	FieldChars := flag.Int("c", 50, "Number of characters in a field")
	flag.Parse()

	FieldCounts := []int{1, 5, 10}
	ItemCounts := []int{0, 1, 10, 100, 1000, 10000, 100000}

	for _, m := range ItemCounts {
		for _, n := range FieldCounts {
			size := getMemorySize(*FieldChars, n, m)
			fmt.Printf(FormatStr, *FieldChars, n, m, size)
		}
	}
}

func getMemorySize(fsize, fcount, icount int) int {
	writeIndex(fsize, fcount, icount)
	return readIndex()
}

func writeIndex(fsize, fcount, icount int) {
	os.RemoveAll("/tmp/i1")

	options := &index.Options{
		Path:  "/tmp/i1",
		ROnly: false,
	}

	idx, err := index.New(options)
	if err != nil {
		panic(err)
	}

	for i := 0; i < icount; i++ {
		fields := make([]string, fcount)
		for i := 0; i < fcount; i++ {
			randstr, err := gostrgen.RandGen(fsize, gostrgen.All, "", "")
			if err != nil {
				panic(err)
			}

			fields[i] = randstr
		}

		err = idx.Put(fields, 123)
		if err != nil {
			panic(err)
		}
	}

	err = idx.Close()
	if err != nil {
		panic(err)
	}
}

func readIndex() int {
	options := &index.Options{
		Path:  "/tmp/i1",
		ROnly: true,
	}

	m1 := &runtime.MemStats{}
	m2 := &runtime.MemStats{}

	runtime.GC()
	runtime.ReadMemStats(m1)

	idx, err := index.New(options)
	if err != nil {
		panic(err)
	}

	runtime.GC()
	runtime.ReadMemStats(m2)

	err = idx.Close()
	if err != nil {
		panic(err)
	}

	return int(m2.Alloc - m1.Alloc)
}
```

### Index on disk

```
package main

import (
	"flag"
	"fmt"

	"github.com/elgs/gostrgen"
	"github.com/gogo/protobuf/proto"
	"github.com/kadirahq/kadiyadb/index"
)

const (
	// FormatStr is used when printing test output
	FormatStr = "Chars: %2d | Fields: %3d | Size: %4d\n"
)

func main() {
	FieldChars := flag.Int("c", 50, "Number of characters in a field")
	flag.Parse()

	FieldCounts := []int{0, 1, 10, 100}

	for _, n := range FieldCounts {
		size := getDiskSize(*FieldChars, n)
		fmt.Printf(FormatStr, *FieldChars, n, size)
	}
}

// Size is calculated by creating an index item and marshalling it.
// The value is currently equal to 2 + FieldCounts * (FieldChars+2).
func getDiskSize(fsize, fcount int) int {
	item := makeUniqueItem(fsize, fcount)
	data, err := proto.Marshal(item)
	if err != nil {
		panic(err)
	}

	return len(data)
}

// Create an index item with random and unique fields
func makeUniqueItem(fsize, fcount int) *index.Item {
	fields := make([]string, fcount)
	for i := 0; i < fcount; i++ {
		randstr, err := gostrgen.RandGen(fsize, gostrgen.All, "", "")
		if err != nil {
			panic(err)
		}

		fields[i] = randstr
	}

	return &index.Item{Fields: fields}
}
```

### Calculate Requirements

```
package main

import (
	"flag"
	"fmt"
)

const (
	// SegmentSize is the size of a segment file
	SegmentSize = 120 * 1024 * 1024

	// SegmentPrealloc is the threshold value to pre allocate new segment
	// This is the minimum number of records space to keep available.
	SegmentPrealloc = 1000

	// IndexFieldOverhead is the number of bytes overhead per field
	IndexFieldOverhead = 2

	// IndexItemOverhead is the number of bytes overhead per item
	IndexItemOverhead = 2

	// IndexHeaderSize is the number of bytes used to store index size
	IndexHeaderSize = 4

	// IndexItemOnTreeSz is the number of bytes required to store an index item
	// in memory. This number is an estimate and a worst case scenario. This value
	// is obtained when there are 5 fields and all of them are unique.
	IndexItemOnTreeSz = 1800

	// BytesPerMB is the number of bytes per megabyte
	BytesPerMB = 1024 * 1024
)

func main() {
	PayloadSize := flag.Int64("p", 12, "Payload size in bytes")
	RecordLength := flag.Int64("d", 180, "Number of points in a record")
	RecordCount := flag.Int64("r", 1000000, "Number of records in the database")
	FieldCount := flag.Int64("f", 5, "Number of fields in index item")
	FieldChars := flag.Int64("c", 50, "Number of characters in a field")
	MaxRWEpochs := flag.Int64("rw", 2, "Number of read-write epochs")
	MaxROEpochs := flag.Int64("ro", 10, "Number of read-write epochs")
	flag.Parse()

	RecordSize := *RecordLength * *PayloadSize
	SegmentLength := SegmentSize / RecordSize

	SegmentCount := (*RecordCount + SegmentPrealloc) / SegmentLength
	if (*RecordCount+SegmentPrealloc)%SegmentLength != 0 {
		SegmentCount++
	}

	TotalBlockSize := SegmentCount * SegmentSize

	IndexFieldSize := *FieldChars + IndexFieldOverhead
	IndexItemSize := *FieldCount*IndexFieldSize + IndexItemOverhead
	IndexItemOnDisk := IndexHeaderSize + IndexItemSize

	TotalIndexSize := *RecordCount * IndexItemOnDisk
	TotalIndexTreeSize := *RecordCount * IndexItemOnTreeSz

	RWEpochMemory := TotalBlockSize + TotalIndexSize + TotalIndexTreeSize
	ROEpochMemory := TotalIndexTreeSize

	fmt.Println("\n** Parameters **")
	fmt.Printf("PayloadSize:     %8d bytes \n", PayloadSize)
	fmt.Printf("RecordLength:    %8d points \n", RecordLength)
	fmt.Printf("RecordCount:     %8d records \n", RecordCount)
	fmt.Printf("FieldCount:      %8d fields \n", FieldCount)
	fmt.Printf("FieldChars:      %8d chars \n", FieldChars)
	fmt.Printf("MaxRWEpochs:     %8d epochs \n", MaxRWEpochs)
	fmt.Printf("MaxROEpochs:     %8d epochs \n", MaxROEpochs)

	fmt.Println("\n** Disk Space Requirements **")
	fmt.Printf("Total Segment Size: %12d MB \n", TotalBlockSize/BytesPerMB)
	fmt.Printf("Total Index Size:   %12d MB \n", TotalIndexSize/BytesPerMB)

	fmt.Println("\n** Memory Requirements **")
	fmt.Printf("Memory Per RW Epoch: %12d MB \n", RWEpochMemory/BytesPerMB)
	fmt.Printf("Memory Per RO Epoch: %12d MB \n", ROEpochMemory/BytesPerMB)
	fmt.Printf("Total Memory for RW: %12d MB \n", RWEpochMemory**MaxRWEpochs/BytesPerMB)
	fmt.Printf("Total Memory for RO: %12d MB \n", ROEpochMemory**MaxROEpochs/BytesPerMB)
}
```