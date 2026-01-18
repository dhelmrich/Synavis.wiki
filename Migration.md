# Migration from PixelStreaming1 to newer systems

PixelStreaming1 has outlived itself and Epic has since moved the bulk of the work to PixelStreaming2. What this means for us is that either we need to migrate, or move to a lower standard.

## The issue with PixelStreaming

PixelStreaming, as an addon, is fundamentally linked to being able to view the rendering as a user. This means that there are many wrappers around user interaction, and more complicated user interaction at that. Particularly from the primary viewpoint of Synavis, this is not necessarily helpful.

That being said, Synavis as a bridge has also benefits for the coupling of user-focused systems, such as a cluster rendering to the desktop via headnodes or the cloud. This is not being removed, just the "SynavisUE" plugin is being revamped.

## What the implementation will look like

I am building the SynavisUE plugin now directly on top of PixelStreaming. This means that in the beginning, the integration into the editor will look a little more awkward before I am able to replicate the elements of the Editor UI that PixelStreaming brings with it. However, this will also greatly alleviate some issues we keep seeing surrounding simulation data transfer.

The standard will be VP9. All hardware-encoded media streams are fundamentally limited by both the availability of encoding chips and the amount of total encoding sessions. Up until recently, the GPU vendors partially restricted the encoding sessions to one (for no real reason).

Rendering -> 2D Render Target -> GPU Conversion into 4:2:0 YUV colour space -> Transfer to CPU via Readback or Buffer Conversion -> Send frame

## pip wheel and building of the Plugin

The Synavis cmake project on Windows will now populate the plugin SynavisBackend with the required libraries which are also included in the plugin via the build code (build.cs).

The project will now also generate a pip wheel on demand. This is in-progress and not as autonomous as I would like it to be, but it will be the vehicle for distributing the Synavis framework from now on.

## LibDataChannel implementation

<img alt="f__Work_SynavisUEBlank_Plugins_SynavisBackend_scheme" style="width:50%" src="https://github.com/user-attachments/assets/7d894f1d-9fb5-4797-8b70-224716158346" />

The main background for the migration is also alleviating some issues surrounding the connection setup. UE demanded a very spcific order of events in PX1, which is likely not the case anymore in PX2. Nonetheless, it is more expedient to establish a custom setup as we can move towards other means of communication, such as redefining what the command map looks like which is transmitted in the beginning. We are also able to now establish direct binary data communication mechanisms which were restricted to interaction events in PX.

## 2025-12-31: VP9 Encoding/Decoding

We are aiming for quality-preserving video formats. The synthetic data streaming, in my experience, does not really rest on latency, as there are other tricks that can be employed in AI training, including playing with what "time" it is. The AI only sees virtual time anyways, and it is better to keep producing high-quality transmitted images to perserve data labels.

Method for the setup will be mainly focused on how to setup sources and sinks of information. The setup of the communication cannot be fully without user involvement, but we can make it a little easier. Of course, having my own WebRTC-based framework included with the Synavis framework has always yielded some learning curve for users, but the new updates will make it a lot easier.

## 2026-01-18: WebRTC Setup

Generally the port is succeeding as we have established most of the base communication features of Synavis again. The remaining issue is the renegotiation or continuous negotiation required to establish video streams. As it stands, `SynavisDrone` will create two streams, one for the Information camera and one for the scene camera.

The base setup of the approach is as follows: 

![Connection Setup](https://github.com/user-attachments/assets/f43b27eb-0cc6-4ba2-9395-3049d26da6a1)

This also means that we conceivably have a multi-step approach to the connection. Particularly it is relevant as we are communicating via multiple approaches, as e.g. the Signalling Server that is part of Synavis will take care of some of the matchmaking one would expect in a higher scalable setting (though it has only a very basic approach to this).

Currently I am experiencing issues regarding renegotiation, particularly the fact that a seemingly well-posed answer SDP is being rejected by SynavisUE. There are a few ways I have attempted to fix the issue, but so far I have not had luck yet. However, once this is concluded and appropriate systems are in place for dynamic negotiation and re-negotiation, we have jumped ahead by multiple features, leading to us being able to showcase a much more complex demonstration than we have showcased before.

## Interested in helping?

Write issues here, [reach out to me](https://www.dirkbaker.eu/), or just get started if you feel extremely confident.