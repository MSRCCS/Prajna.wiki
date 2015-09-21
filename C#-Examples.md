## The First Prajna C# example walk-through 

First of all, in VS2015, create a C# Windows Console Application. Please set the solution platform as _"x64"_. Currently, Prajna is x64 only. 

Then, [install Prajna from Nuget](Use-Prajna#installation). (For user who builds Prajna from source code directly, please add references to locally built Prajna dlls directly (located in _"bin/DebugX64/CoreLib"_ or _"bin/ReleaseX64/CoreLib"_)

Now, add the following namespaces

```C#
using Prajna.Core;
using Prajna.Api.CSharp;
using Prajna.Api.CSharp.Linq;
```

The next step is to [create a cluster object](Use-Prajna#prajna-cluster). For this walk-through, assume we use a [local cluster](Local Cluster) with 2 nodes.

```C#
Prajna.Core.Environment.Init();
var cluster = new Cluster("local[2]");
```

Now, we are going to use the cluster to count the number of words of a document.

```C#
var corpus = File.ReadAllLines(path-to-text-file);
var count =
    (new DSet<string> { Name = "WordCount", Cluster = cluster })
    .Distribute(corpus)
    .SelectMany(l => l.Split(' '))
    .Count();

Console.WriteLine("Count = {0}", count);
```

The computation is done via the transformations and actions on a [DSet](http://msrccs.github.io/Prajna/reference/prajna-api-csharp-dset-1.html), which represents a distributed dataset. 

Finally, clean up the environment,

```C#
Prajna.Core.Environment.Cleanup();
```

## More C# Examples

More C# examples can be found [here](https://github.com/MSRCCS/Prajna/tree/master/samples/examples/CSharpExamples). More will be added over the time.

## Documentation
* [Prajna: Cloud Service and Interactive Big Data Analytics (Distributed Platform Building Leverage Functional Programming)](http://msrccs.github.io/Prajna/paper/Prajna_v1.pdf)
* [API references](http://msrccs.github.io/Prajna/reference/index.html)