# Welcome to the WebRTCBridge wiki!

This is a project of the Jülich Supercomputing Centre and Institute of Bio- and Geosciences 3 of the Forschungszentrum Jülich GmbH, the University of Iceland, and the Gauss Centre for Supercomputing.

This project focusses on using Synthetic Data for Machine Learning frameworks and provides the infrastructure to make these processes work.

## What this pipeline is for

This is a project that contains a framework to couple Simulation with Unreal Engine and Training Toolsets, entirely dependent on the standardized WebRTC itself. Standard compliant frameworks will be supported and we are going to present Demos soon.

## How the Pipeline Works

You can find information on how this pipeline works here.

* [Setup Unreal on a Compute Cluster](Setup-Unreal)
* [Setup Pixelstreaming](Setup-Pixelstreaming)
* [Setup OpenCV+Horovod+TensorFlow](Setup-Learning)

As of July 2022, I am working towards encapsulating WebRTC protocols to be able to utilize its power in an HPC setting.

*What does this mean?* - Essentially, I am working towards building the bridge between a distributed training framework on an HPC machine that utilizes cloud-hosted visualization. This is the furthest distance of services I can think of and I will model the use of this library after this application case. I am aiming at finalizing this in 2022.

[Encapsulated WebRTC](webrtcbridge)