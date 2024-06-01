# Setup for the course

To complete the task of the course, head over to Jupyter JSC and log into a new Jupyter instance on a GPU node.
This is still possible while the training program is in use - for further use of the Synavis framework, particularly on JSC cluster nodes, feel free to contact me and we can talk about setting something up.

1. `cd $PROJECT`
2. `source env4syn.sh`
3. `mkdir TEST234324`
Make your own unique directory
4. `cp template.py TEST234324/run.py`
5. `/p/project/training2417/signallingrun.sh`
6. `/p/project/training2417/unrealrun.sh &> /dev/null`
7. `import json json.loads("")`
8. `python run.py`

# JSON Request List

All JSON requests to the SynavisUE instance must contain a `type` key which states the kind of request.
The system cannot answer requests that do not contain this key.

## Query and Property

The request keys `query` and `parameter` both require the use of `object` as key.
If the `query` command does not receive an `object` key, it will output all entities within the scene by their top-level unique identifiers (their instance name).

### How to refer to an object

The object will always be referred to by its place in the object hierarchy.
This means that for a `USceneComponent` called `Light` that is attached to an actor `SunSky`, the reference will be `{"type":"query", "object":"SunSky.Light"}`. Doublecheck that the names are actually how they object is called in the scene, as Unreal tends to give decorations to the instance names, such as `SynavisDrone_C_1`.

The prompt `{type:query, object:SunSky.Light}` will result in a list of properties in the format `name:type` which can be set using `type:parameter,property:name` using the name of the property with the full identifier at the start:

```json
{
  "type": "parameter",
  "object": "SunSky.Light",
  "property": "Intensity",
  "value": 10.0
}
```

## Continuous query: Tracking

The `track` command is built similarly to the `query` command for a specific property. However, the `track` command will cause Synavis to transmit the requested property at each frame, indicated by the timestamp to be able to match to the RTP packages (which contain the video information).

## Continuous query: Scheduling

In addition to the tracking command, there is futhermore the option to `schedule` a command for the execution on a regular or one-time delayed basis.

To do this, the command is called `schedule` and the nested JSON command in `command` is being saved for later execution.

An example of this is

```json
{
  "type": "schedule",
  "command": {"type": "query", "object": "SynavisDrone", "property": "Position"},
  "time": 0.0,
  "repeat": 1.0
}
```

The above command will save a prompt for the drone's position, starting immediately and repeating every 1 second.
Default values for time and repeat are 0 seconds and no repeat respectively.
To remove the repetition from the schedule, just omit the parameter.

# Transmitting a Geometry

The geometry transmission might not be totally obvious and thus, this description will first give a general overview.
In Synavis, there is a function to transmit a geometry, which is called `SendGeometry` available in both C++ and Python.
Independent of further customization, that function will transmit the geometry given and a new actor will have been placed in the scene the next time the `query` command is called.

It is important to consider the fact that a geometry can be potentially quite large and its transmission might not be immediately possible.
Synavis will automatically take over the sending of the geometry and briefly replace the callback function of the message channel by an intermittent callback, so do not be surprised if you do not see any messages concerning geometries in your buffer or callback. (This is independent of the experimental feature of multiple callbacks).

## Direct transmission

Users might choose to directly submit their smaller geometries via the Synavis framework. As a result of the JSON communication nature, you need to _encode_ the data before submission. This includes taking the whole point array (in float points) and creating a _byte representation_ of it.
You can then submit the _base64_ encoded byte representation with the qualifier `points` within the JSON command.
This method is more lossless than transmitting an ANSI character representation of the floats (such as 1.3).

To transmit a geometry directly, use the `directbase64` command. An example of its use can be found here:

```python
import base64
import Synavis as rtc
import numpy as np

...

points = points.flatten()
data = {"type": "directbase64"}
data["points"] = base64.b64encode(np.array(points).astype("float64")).decode("utf-8")
data["triangles"] = base64.b64encode(np.array(triangles).astype("int32")).decode("utf-8")
data["normals"] = base64.b64encode(np.array(normals).astype("float64")).decode("utf-8")
dataconnector.SendJSON(data)
```

As a brief note of explanation: the JSON data must not exceed the message size that UE imposes on the messages that are being sent through the data channel.
This is not uncommon for communication frameworks and even high-throughput communication frameworks _might_ split the transmission of messages.
Synavis will also print a warning for RTC users about the maximum message length, which must not exceed `65536` characters, as the UE size byte is a `uint16` type entry.


