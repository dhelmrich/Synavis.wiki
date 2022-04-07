# How to setup Unreal Engine on a Compute Cluster (in progress)

We are focussing this introduction on the Jülich Supercomputing Cluster JURECA or JUWELS, but theoretically this should work on other similarly built supercomputers.

Beware that this is necessarily something that you can play around with. When I started building UE on the supercomputer, I cause trouble with the system. This document is there so that others can avoid some pitfalls you might encounter. I highlighted some of this in this years course on Unreal Engine for Science already.

## Update on Unreal Engine 5

On our setup, for unknown reasons, the maximum number of file handles as defined in `FUnixPlatformFile` does not suffice on our system and it will run into the `yield` so much that I had no patience to let it run. I set the number to 4000 and the building works. You might not want to change this in certain circumstances, but as I am building in shared memory, the number of file handles there is not really an issue.

## Where to build Unreal Engine

It is advisable to build the Unreal Engine, and all subsequent projects, in shared memory. This is located in `/dev/shm` and it is advisable to first check `df` to make sure that there is enough space in case of building on the login node. Beware that on a login node, you might have restrictions w.r.t. the amount of cores you can use concurrently or w.r.t. open file handles.

## How to build UE

`mkdir /dev/shm/fakename1`
`cd /dev/shm/fakename1`

Here you might choose to either use ssh or https with a token. This token you can generate in github under **Settings** -> **Developer Settings** -> **Personal Access Tokens**. You don't need to generate a token with any write rights here, just a simple read-only token would suffice.

`git clone --single-branch --depth 1 -b UE_VERSION https://github.com/EpicGames/UnrealEngine.git`

I usually do a slightly stricter version of the shallow clone as it helps reduce bloat for projects that are only used.
Alternatively, you can do this process by using an Unreal Engine container if that is possible on your platform and workflow (https://unrealcontainers.com/).

`cd UnrealEngine/`
`./Setup.sh`

This will take a while. Unreal pulls dependencies and everything that could be needed. The next step is to actually build the applications that are needed. Beware that at this point, you might not actually have control over how many cores are being used. In the folder `Engine/Saved/UnrealBuildTool/` there are two xml files: `BuildConfiguration.xml` and `BuildConfiguration.Schema.xml`.

This is where you can, with the `MaxParallelActions` tag, restrict the amount of concurrent operations taken by UE. This is especially important on login nodes, for example, where you are restricted as a user w.r.t. the amount of cores you can use. This prevents UE from trying to spawn more processes (because logical cores are detectable still) than are allocated to you.

