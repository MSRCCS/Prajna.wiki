This page contains information and instructions on contributing to Prajna project.

<h2> F# </h2>
Prajna is authored using [F#](http://fsharp.org/). To learn F#, use the resources listed [here](http://fsharp.org/about/learning.html). 

## Contribute via GitHub
The below assumes the knowledge of using [Git](https://git-scm.com/), and Git has been [properly installed and configured to use GitHub](https://help.github.com/articles/set-up-git/).

1. Please read GitHub documentation on [Contributing](https://guides.github.com/activities/contributing-to-open-source/) and [Collaborating](https://help.github.com/categories/collaborating/) to understand the basic process on how to contribute to an open source project, such as Prajna.
2. Fork [MSRCCS/Prajna](https://github.com/MSRCCS/Prajna)
3. Work on features or bug fixes in contributor's fork. 
  * Please add the following the following configuration is set for the cloned repo

    `core.eol = lf`

    `core.autocrlf = input`

    It can be done globally in [core] section of user's .gitconfig
  * Configure your editor to use LF as line endings. (Especially on windows)
4. Once it is ready, submit a [pull request](https://help.github.com/articles/creating-a-pull-request/) for merging back to [MSRCCS/Prajna](https://github.com/MSRCCS/Prajna). 
  * Sometimes, there might be trivial commits that should be squashed before creating the pull request. Please read [here](https://github.com/ginatrapani/todo.txt-android/wiki/Squash-All-Commits-Related-to-a-Single-Issue-into-a-Single-Commit) and [here](http://makandracards.com/makandra/527-squash-several-git-commits-into-a-single-commit) on how to do it.
5. The pull request will be built by AppVeyor, reviewed, and merged when taken.

## Build

1. Prajna is using [FAKE](http://fsharp.github.io/FAKE/) for build. 
2. On Windows, please install [Visual Studio 2015](https://www.visualstudio.com/en-us/products/vs-2015-product-editions.aspx), then open [VS 2015 Command Prompt](https://msdn.microsoft.com/en-us/library/ms229859(v=vs.110).aspx) (preferred, but normal cmd should work too), type 

      > build

3. Useful build commands
  * build, build Debug:  clean build of DebugX64
  * build Release: clean build of ReleaseX64
  * build D: incremental build of DebugX64
  * build R: incremental build of ReleaseX64

4. Run Unit Tests

"build", "build Debug", and "build Release" will also run unit tests as part of the build. The UT uses NUnit, the runner of which still depends on .Net 2.0. If .Net 2.0 was not installed on the machine, there'll be a build error. To install .Net 2.0, please use [Turn Windows features on or off](http://windows.microsoft.com/en-us/windows/turn-windows-features-on-off#1TC=windows-7),  select ".Net Framework 3.5 (includes .Net 2.0 and 3.0). 

Note: Prajna tests include component micro-benchmarks marked with the NUnit "Performance" category. These test are excluded from the build for speed, but are still run by the Run All Tests command in Visual Studio.

## Visual Studio

1. Use Visual Studio 2015 to open Prajna.sln
2. To build in VS, select "x64" in Solution Platforms drop-down, then build the solution.
3. Unit test. Prajna uses [NUnit](http://www.nunit.org/index.php?p=docHome&r=2.6.4) as the test framework. 
   * To run/debug the tests in VS, please install [NUnit Test Adapter](http://nunit.org/index.php?p=vsTestAdapter&r=2.6.4) for VS2015.
   * In Test -> Test Settings -> Default Processor Architecture, select "x64"
   * Open Test Explorer via Test -> Windows -> Test Explorer
   * Rebuild the solution, the tests should show up in Test Explorer
4. Other VS tips
   * [Enable parallel build for F# projects](https://github.com/Microsoft/visualfsharp/pull/487#issuecomment-110292017)
   * [Visual F# Power Tools](http://fsprojects.github.io/VisualFSharpPowerTools/) is very useful when working on F#.
   * [Strip'em](http://www.grebulon.com/software/stripem.php) helps maintain using LF as line ending 

## Package Management

Prajna uses [Paket](https://fsprojects.github.io/Paket/) for package management. 

1. Add a new package: update [paket.dependencies](https://fsprojects.github.io/Paket/dependencies-file.html), then run [paket update](https://fsprojects.github.io/Paket/paket-update.html).

   > .paket\paket.exe update

2. Reference a package for a project. Edit/Add the [paket.references](https://fsprojects.github.io/Paket/references-files.html) file, then run paket update.

## Use Prajna
Contributors are effectively also users. Please refer to [Use Prajna](Use Prajna) for how to use Prajna with either [Local Cluster](Local Cluster) or a [deployment](Deploy Prajna) to a Windows cluster.

## Prajna internals

* [Prajna: Cloud Service and Interactive Big Data Analytics](http://msrccs.github.io/Prajna/paper/Prajna_v1.pdf)

## Discussions and Questions
For discussions, questions, and feedback, please [open new issues](https://github.com/MSRCCS/Prajna/issues).