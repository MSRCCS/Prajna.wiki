This page contains information and instructions on using Prajna.

## Installation
The Prajna package can be installed from [Nuget](https://www.nuget.org/packages/Prajna):

> PM> Install-Package Prajna -Pre

Please note that it is still in _pre-release phase_. 

The package contains
* Libraries (under lib/net45) that are used for develop Prajna applications
 * Prajna.dll
 * Prajna.Tools.dll
* Prajna client (under tools/Client) that is to be deployed to a cluster. 
* PrajnaClusterStatus (under tools/ClusterStatus): a simple GUI tool for getting some status of the cluster.
* Deployment scripts (under tools/scripts).

## Prajna Cluster
For now, there are two different ways of setting up a Prajna Cluster:
* Use a [local cluster](Local-Cluster), which does not require a deployment.
* Deploy Prajna client to a set of windows machines, then form a cluster using some or all of them.

## Walk-through via examples.
Now with the cluster, we can meet our first example walk-through
* For C# users: [The first C# example walk-through](C%23-Examples#the-first-prajna-c-example-walk-through)
* For F# users: [The first F# example walk-through](F%23-Examples#the-first-prajna-f-example-walk-through)

## Documentation
* [Prajna: Cloud Service and Interactive Big Data Analytics (Distributed Platform Building Leverage Functional Programming)](http://msrccs.github.io/Prajna/paper/Prajna_v1.pdf)
* [API references](http://msrccs.github.io/Prajna/reference/index.html)

## Data Analytics Examples
* [Examples for C# users](https://github.com/MSRCCS/Prajna/tree/master/samples/examples/CSharpExamples)
* [Examples for F# users](https://github.com/MSRCCS/Prajna/tree/master/samples/examples/FSharpExamples)

## Ask Questions 
For questions, feature requests, and feedback, please [open new issues](https://github.com/MSRCCS/Prajna/issues). 