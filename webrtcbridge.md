# Encapsulated WebRTC

It was shown already that WebRTC by itself has a lot of compatability issues with certain networks architectures. This bridge does *not* mitigate that problem. Instead, we work around it by tunneling the actual connection but doing two WebRTC setups independent of each other.