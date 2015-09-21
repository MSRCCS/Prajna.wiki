This document describes the basics on Prajna deployment.

# Introduction

## Machine provision, deployment, and launch the client

The essential of Prajna deployment to a cluster (or just a set of machines) is to copy and launch the Prajna client to each properly provisioned machine. 

A Prajna client is going to use 
* a port for accepting job requests
* a range of ports to communicate between peers

So the most basic requirement for a machine is to open these ports. Thereafter, the Prajna client can be launched using these ports. Of course, these machines need to be accessible from the machine where user runs Prajna applications.

The client is called "PrajnaClient.exe"
* For user of the [Nuget package](Use-Prajna#installation), when the Prajna package is installed, the client and its dependencies are located in subfolder _"tools\Client"_
* For user of the GitHub source code, after the source tree is built, the client and its dependencies are located in subfolder _"bin\ReleaseX64\Client"_ or _"bin\DebugX64\Client"_