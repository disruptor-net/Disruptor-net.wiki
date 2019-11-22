# Getting the Disruptor

The .NET Disruptor is available  as a [NuGet package](https://www.nuget.org/packages/Disruptor).
```
PM> Install-Package Disruptor
```

# Basic Event Produce and Consume
To get started with the Disruptor we are going to consider very simple and contrived example, one that will pass a couple of values from a producer to a consumer, where the consumer will simply print out the values. Firstly we will define the event that will carry the data.
```cs
public class SampleEvent
{
    public int Id { get; set; }
    public double Value { get; set; }
}
```
Once we have the event defined we need to create a consumer that will handle these events. In our case all we want to do is print the value out the the console.
```cs
public class SampleEventHandler : IEventHandler<SampleEvent>
{
    public void OnEvent(SampleEvent data, long sequence, bool endOfBatch)
    {
        Console.WriteLine($"Event: {data.Id} => {data.Value}");
    }
}
```
### Publishing
We will need a source for these events, for the sake of an example I am going to assume that the data is coming from some sort of I/O device, e.g. network or file.
```cs
public class SampleEventProducer
{
    private readonly RingBuffer<SampleEvent> _ringBuffer;

    public SampleEventProducer(RingBuffer<SampleEvent> ringBuffer)
    {
        _ringBuffer = ringBuffer;
    }

    public void ProduceUsingRawApi(ReadOnlyMemory<byte> input)
    {
        // Grab the next sequence
        var sequence = _ringBuffer.Next();
        try
        {
            // Get the event in the Disruptor for the sequence
            var data = _ringBuffer[sequence];

            // Fill with data
            data.Id = MemoryMarshal.Read<int>(input.Span);
            data.Value = MemoryMarshal.Read<double>(input.Span.Slice(4));
        }
        finally
        {
            // Publish the event
            _ringBuffer.Publish(sequence);
        }
    }

    public void ProduceUsingScope(ReadOnlyMemory<byte> input)
    {
        using (var scope = _ringBuffer.PublishEvent())
        {
            var data = scope.Event();

            // Fill with data
            data.Id = MemoryMarshal.Read<int>(input.Span);
            data.Value = MemoryMarshal.Read<double>(input.Span.Slice(4));

            // The event is published at the end of the scope
        }
    }
}
```
What becomes immediately obvious is that event publication becomes more involved than using a simple queue. This is due to the desire for event preallocation. It requires (at the lowest level) a 2-phase approach to message publication, i.e. claim the slot in the ring buffer then publish the available data. It is also necessary to wrap publication in a try/finally block. If we claim a slot in the Ring Buffer (calling RingBuffer.next()) then we must publish this sequence. Failing to do so can result in corruption of the state of the Disruptor. Specifically, in the multi-producer case this will result in the consumers stalling and being unable to recover without a restart. 

The final step is to wire the whole thing together. It is possible to wire all of the components manually, however it can be a little bit complicated so a DSL is provided to simplify construction. Some of the more complicated options are not available via the DSL, however it is suitable for most circumstances.
```cs
public class SampleProgram
{
    public static void Main()
    {
        // Specify the size of the ring buffer, must be power of 2.
        const int bufferSize = 1024;

        // Construct the Disruptor
        var disruptor = new Dsl.Disruptor<SampleEvent>(() => new SampleEvent(), bufferSize);

        // Connect the handler
        disruptor.HandleEventsWith(new SampleEventHandler());

        // Start the Disruptor, starts all threads running
        disruptor.Start();

        // Get the ring buffer from the Disruptor to be used for publishing.
        var ringBuffer = disruptor.RingBuffer;

        var producer = new SampleEventProducer(ringBuffer);
        var memory = new Memory<byte>(new byte[12]);

        for (var i = 0; ; i++)
        {
            MemoryMarshal.Write(memory.Span, ref i);

            producer.ProduceUsingRawApi(memory);

            Thread.Sleep(1000);
        }
    }
}
```

# Basic Tuning Options

Using the above approach will work functionally in the widest set of deployment scenarios. However, if you able to make certain assumptions about the hardware and software environment that the Disruptor will run in then you can take advantage of a number of tuning options to improve performance. There are 2 main options for tuning, single vs. multiple producers and alternative wait strategies.

## Single vs. Multiple Producers

One of the best ways to improve performance in concurrent systems is to adhere to the [Single Writer Principle](http://mechanical-sympathy.blogspot.co.nz/2011/09/single-writer-principle.html), this applies to the Disruptor. If you are in the situation where there will only ever be a single thread producing events into the Disruptor, then you can take advantage of this to gain additional performance.

```cs
// Construct the Disruptor with a SingleProducerSequencer
var disruptor = new Disruptor<SampleEvent>(() => new SampleEvent(), 1024, TaskScheduler.Default, ProducerType.Single, new BlockingWaitStrategy());
```

To give an indication of how much of a performance advantage can be achieved through this technique we can change the producer type in the [one-to-one](https://github.com/disruptor-net/Disruptor-net/blob/876ee5100b4706442f7a79f1352904904a3003ca/src/Disruptor.PerfTests/Sequenced/OneToOneSequencedThroughputTest.cs) performance test. Tests run on i7 Skylake Surface Pro.

### Multiple Producer

```
Run: Ops:  30 632 473 - Duration: 3,265 (ms) - GC: 0 - 0 - 0 - Batch %: 47.52% - Average Batch Size: 2
Run: Ops:  32 414 372 - Duration: 3,085 (ms) - GC: 0 - 0 - 0 - Batch %: 48.78% - Average Batch Size: 2
Run: Ops:  27 674 477 - Duration: 3,613 (ms) - GC: 0 - 0 - 0 - Batch %: 43.76% - Average Batch Size: 2
Run: Ops:  27 396 708 - Duration: 3,650 (ms) - GC: 0 - 0 - 0 - Batch %: 43.69% - Average Batch Size: 2
Run: Ops:  26 942 513 - Duration: 3,712 (ms) - GC: 0 - 0 - 0 - Batch %: 43.25% - Average Batch Size: 2
```

### Single Producer

```
Run: Ops:  60 829 219 - Duration: 1,644 (ms) - GC: 0 - 0 - 0 - Batch %: 69.33% - Average Batch Size: 3
Run: Ops:  59 276 767 - Duration: 1,687 (ms) - GC: 0 - 0 - 0 - Batch %: 67.81% - Average Batch Size: 3
Run: Ops:  55 893 516 - Duration: 1,789 (ms) - GC: 0 - 0 - 0 - Batch %: 66.03% - Average Batch Size: 3
Run: Ops:  60 821 017 - Duration: 1,644 (ms) - GC: 0 - 0 - 0 - Batch %: 68.85% - Average Batch Size: 3
Run: Ops:  54 008 649 - Duration: 1,852 (ms) - GC: 0 - 0 - 0 - Batch %: 65.17% - Average Batch Size: 3
```
