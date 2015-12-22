## Communication between devices and the controller

Homie devices communicate through MQTT. The MQTT broker listens on port **35589**.

To efficiently parse messages, Homie defines a few rules related to topic names.

* `devices/#deviceId#`: this is the base topic name. Each device must have a unique device ID. This ID MAY be composed of lowercase letters from `a` to `z`, numbers from `0` to `9`, and it MAY contain `-`, but MUST NOT start or end with a `-`.

### Device properties

* `devices/#deviceId#/$#deviceProperty#`: a property starting with a `$` at the third level of the path is related to the device. The property MUST be one of these:

<table>
  <tr>
    <th>Property</th>
    <th>Direction</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>$online</td>
    <td>Device → Controller</td>
    <td>`true` when the device is online, `false` when the device is offline (through LWT)</td>
  </tr>
  <tr>
    <td>$localip</td>
    <td>Device → Controller</td>
    <td>IP of the device on the local network</td>
  </tr>
  <tr>
    <td>$version</td>
    <td>Device → Controller</td>
    <td>Version of the firmware running on the device</td>
  </tr>
  <tr>
    <td>$nodes</td>
    <td>Device → Controller</td>
    <td>Nodes the device has, with format `id:type` separated by `,` if there are multiple nodes</td>
  </tr>
  <tr>
    <td>$ota</td>
    <td>Controller → Device</td>
    <td>Latest OTA version available for the device</td>
  </tr>
</table>

For example, a `sample-device` with a temperature and an humidity sensor would send:

```
devices/sample-device/$online → true
devices/sample-device/$localip → 192.168.0.10
devices/sample-device/$version → 1.0.0
devices/sample-device/$nodes → temperature:temperature,humidity:humidity
```

And it would receive:

```
devices/sample-device/$ota ← 1.0.1
```

At this point, it would know there is an OTA update available, since `$ota` is different from `$version`.

### Node properties

* `devices/#deviceId#/#nodeId#/#property#`: `nodeId` is the ID of the node, as defined in the `$nodes` device property. `property` is the property of the node that is getting updated. You can see all properties by node type at [Types of nodes](https://github.com/marvinroger/homie/wiki/Types-of-nodes).

For example, our `sample-device` above would send:

```
devices/sample-device/temperature/temperature → 12.07
devices/sample-device/humidity/humidity → 79
```

* `devices/#deviceId#/#nodeId#/#property#/set`: the device can subscribe to this topic if the property is *settable* from the controller, in case of actuators. 

Any other topic is considered invalid.