# Setup for the course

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

`{
  "type": "parameter",
  "object": "SunSky.Light",
  "property": "Intensity"
  "value": 10.0
}`

