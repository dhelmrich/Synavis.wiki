# WebRTCBridge Communication Framework

It was shown already that WebRTC by itself has a lot of compatability issues with certain networks architectures. This bridge does *not* mitigate that problem. Instead, we work around it by tunneling the actual connection but doing two WebRTC setups independent of each other.

## Local Peer Copy

On setup of the WebRTC connection, we are sharing the SDP with the endpoints. The SDP (in JSON format) can be shared between the bridge instances. They will in turn trigger the setup of the individual connections. For a offer/answer pattern, the receiver of the offer sets up its peer copy first (`class Adapter` or derived class), after which the answer is created. With the answer, the sender of the offer/receiver of the answer will setup the other peer copy.

Events pertaining the reception of packages on any stream or on the data channels will be forwarded to the bridge connection socket where they will be sent. Here, we will make sure that the disambiguation is done correctly on the bridge classes, by using RTP header extensions.

## Remote client copy

Particularly notable is the structure and mechanisms of the remote client. This is a program that mimicks your local WebRTC application in terms of communication. This includes the setup of the WebRTC communication via the SDP and ICE information. The latter is being discarded as the streams are handled by the bridge itself, the former is setup as in your application.

Note that we cannot reliably ensure QA package correctness at this point, so it would probably be best to not try to make heavy use of this option. The bridge unavoidably introduces some overhead during the package relay.