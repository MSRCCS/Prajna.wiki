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
* [Deploy Prajna client](Deploy-Prajna) to a set of windows machines, then form a cluster using some or all of them.

## Walk-through via examples
Now with the cluster, we can meet our first example walk-through
* For C# users: [The first C# example walk-through](C%23-Examples#the-first-prajna-c-example-walk-through), and [more examples](https://github.com/MSRCCS/Prajna/tree/master/samples/examples/CSharpExamples)
* For F# users: [The first F# example walk-through](F%23-Examples#the-first-prajna-f-example-walk-through), and [more examples](https://github.com/MSRCCS/Prajna/tree/master/samples/examples/FSharpExamples)

Prajna is built and supported in x64 configuration. Please build your project using x64 configuration, and remove AnyCPU configuration. 

## Documentation
* [Prajna: Cloud Service and Interactive Big Data Analytics](http://msrccs.github.io/Prajna/paper/Prajna_v1.pdf)
* [API references](http://msrccs.github.io/Prajna/reference/index.html)

## Source code on demand

The PDBs shipped in the Nuget packages are [source indexed](https://msdn.microsoft.com/en-us/library/windows/desktop/ms680641(v=vs.85).aspx) using [SourceLink](http://ctaggart.github.io/SourceLink/). It allows users to download on demand the exact version of the source files that were used to build the nuget package while debugging from Visual Studio. To take advantage of the source index PDBs, please [enable the source server support in Visual Studio](http://ctaggart.github.io/SourceLink/visualstudio.html). 

When debugging, user can step directly into the source code of Prajna. The source code is downloaded on demand. For F# users, if [Visual F# Power Tools](https://fsprojects.github.io/VisualFSharpPowerTools/) is installed, you can hit F12 and view the source code during design time. 

## Ask Questions 
For questions, feature requests, and feedback, please [open new issues](https://github.com/MSRCCS/Prajna/issues). 