Prajna allows an application to create a local cluster. The local cluster is by default running within application's  process and requires no extra deployment. The purpose of local cluster is to allow user to experiment/learn Prajna APIs, and to test the code locally before using a real cluster. 

To create local cluster in code, simply do the following in C#:

```C#
Prajna.Core.Environment.Init();
var cluster = new Cluster("local[2]");

// Use the cluster in other APIs

Prajna.Core.Environment.Cleanup();
```

The above code creates a local cluster with 2 nodes and returns a "cluster" object that will be supplied to other Prajna APIs. Use the "local[n]" syntax, one can create a local cluster with "n" nodes. 