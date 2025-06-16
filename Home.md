# Welcome to the Synavis wiki!

This is a project of the Jülich Supercomputing Centre and Institute of Bio- and Geosciences 3 of the Forschungszentrum Jülich GmbH, the University of Iceland, and the Gauss Centre for Supercomputing.

This project focuses on using Synthetic Data for Machine Learning frameworks and provides the infrastructure to make these processes work.

Introduction video: https://www.youtube.com/watch?v=H9cw_aE-l3A

## What this pipeline is for

This is a project that contains a framework to couple Simulation with Unreal Engine and Training Toolsets, entirely dependent on the standardized WebRTC itself. Standard compliant frameworks will be supported and we are going to present Demos soon.

## How the Pipeline Works

You can find information on how this pipeline works here.

* [Setup Unreal on a Compute Cluster](Setup-Unreal)
* [Setup Pixelstreaming](Setup-Pixelstreaming)
* [Setup OpenCV+Horovod+TensorFlow](Setup-Learning)
* [Import Data into Unreal](data-connection)
* [SynavisUE Commands](SynavisUE-Commands)

## Getting Started

### System requirements

An open port and the ability to listen on ports on a system is needed to run the Synavis framework. On most HPC systems, this will be permitted, and within high-throughput networks, port binding might not even be restricted.

In general, a discrete GPU is preferred, and if certain vendor-specific components are to be used, the corresponding GPU is necessary. This includes raytracing (which might require an RTX GPU) or less specific but instrumental chips such as encoding/decoding if H264 or H265 are to be used for the video stream.

## Work in literature

Synavis inaugural description --> in silico Plants: https://doi.org/10.1093/insilicoplants/diad022

Synavis HPC Use-Cases and infrastructural considerations --> Nordic e-Infrastructure Collaboration: https://link.springer.com/chapter/10.1007/978-3-031-86240-3_11

Newest Preprint using Photosynthesis simulation in-the-loop: https://www.biorxiv.org/content/10.1101/2025.02.06.633870v1.full

[Encapsulated WebRTC](webrtcbridge)