## The First Prajna F# example walk-through 

First of all, in VS2015, create a F# Windows Console Application. Please set the solution platform as _"x64"_. Currently, Prajna is x64 only. 

Then, [install Prajna from Nuget](Use-Prajna#installation). (For user who builds Prajna from source code directly, please add references to locally built Prajna dlls directly (located in _"bin/DebugX64/CoreLib"_ or _"bin/ReleaseX64/CoreLib"_)

(Note: Prajna does not work with F# Interactive yet, please try the example with a console application.)

Now, add the following namespaces

```F#
open Prajna.Core;
open Prajna.Api.FSharp;
```

The next step is to [create a cluster object](Use-Prajna#prajna-cluster). For this walk-through, assume we use a [local cluster](Local Cluster) with 2 nodes.

```F#
Environment.Init();
let cluster = Cluster("local[2]");
```

Now, we are going to use the cluster to count the number of words of a document.

```C#
let corpus = File.ReadAllLines(path-to-a-text-file)
let count = 
    DSet<_>( Name = "WordCount", Cluster = cluster)
    |> DSet.distribute(corpus)
    |> DSet.collect(fun l -> l.Split(' ') |> Seq.ofArray)
    |> DSet.count

printfn "Count = %d" count
```

The computation is done via the transformations and actions on a [DSet](http://msrccs.github.io/Prajna/reference/prajna-api-fsharp-dset-1.html), which represents a distributed dataset. 

Finally, clean up the environment,

```F#
Environment.Cleanup();
```

## More F# Examples

More F# examples can be found [here](https://github.com/MSRCCS/Prajna/tree/master/samples/examples/FSharpExamples). More will be added over the time.

## Documentation
* [Prajna: Cloud Service and Interactive Big Data Analytics (Distributed Platform Building Leverage Functional Programming)](http://msrccs.github.io/Prajna/paper/Prajna_v1.pdf)
* [API references](http://msrccs.github.io/Prajna/reference/index.html)