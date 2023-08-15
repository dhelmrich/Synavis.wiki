# Setting up the OpenCV training environment

OpenCV is an image analysis package that is also available in python. It provides a lot of the functionality that we are using, for example stream capture with different decoders.

OpenCV also provides a lot of image analysis methods, and can be the basis of very strong pipelines. In fact, some very major plant image analysis pipelines are implemented using OpenCV, and I have often encountered it in different circumstances.

It is not mandatory to use OpenCV in this instance. I will briefly explain what steps are involved in using the Synavis framework and its callbacks here.

With a running `MediaReceiver`, it is possible to attach your own handler using the callback for the application, which is `Synavis::MediaReceiver::FrameReceptionCallback`, an `std::optional<std::function<void(rtc::binary)>>`. In Python, you can pass a function or a lambda to this method as well. The class will check whether this is set and then pass on the data accordingly.

When using a custom endpoint and the Synavis bridge, or when not using the framework at all, you will receive this data through the `OnMessage` callbakc in the `rtc::Track` class. This should be fairly uniform between WebRTC implementations, and it definitely is between [libdatachannel](https://github.com/paullouisageneau/libdatachannel) and [libwebrtc](https://webrtc.googlesource.com/).