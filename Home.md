## InputFormat

The default **TextInputFormat** reads lines of text files. The **key** it emits for each record is the byte offset of the line read (as a _LongWritable_), and the **value** is the contents of the line up to the terminating '\n' character (as a _Text_ object)

```java
// Good code
public class NLinesInputFormat extends TextInputFormat{
    @Override
    public RecordReader<LongWritable, Text> createRecordReader(InputSplit split, TaskAttemptContext context) {
        return new NLinesRecordReader();
    }
}
```