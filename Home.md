## InputFormat

The InputFormat defines how to read data from a file into the Mapper instances.
The default **TextInputFormat** reads lines of text files. The **key** it emits for each record is the byte offset of the line read (as a _LongWritable_), and the **value** is the contents of the line up to the terminating '\n' character (as a _Text_ object)

Another important job of the InputFormat is to divide the input data sources (e.g., input files) into fragments that make up the inputs to individual map tasks.

https://github.com/ouriel26/Hadoop/blob/master/FileInputFormat.java

```java
// Good code
public class NLinesInputFormat extends TextInputFormat{
    @Override
    public RecordReader<LongWritable, Text> createRecordReader(InputSplit split, TaskAttemptContext context) {
        return new NLinesRecordReader();
    }
}
```