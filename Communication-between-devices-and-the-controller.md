## Communication between devices and the controller

Homie uses MQTT as network protocol. To efficiently parse messages, it defines a few rules related to topic names.

* `devices/#deviceId#`: this is the base topic name. Each device must have a unique device ID. This ID is conventionally composed of lowercase letters from `a` to `z`, or/and numbers from `0` to `9`, or/and it may contain `-`, but neither at the beginning, nor at the end.

### Device properties

* `devices/#deviceId#/$#deviceProperty#`: each property starting with a `$` is related to the device. There are several device related properties:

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

* `devices/#deviceId#/#nodeId#/#property#`: `nodeId` is the ID of the node, as defined in the `$nodes` device property. `property` is the proporty of the node that is getting updated. You can see all properties by node type at [Types of nodes](https://github.com/marvinroger/homie/wiki/Types-of-nodes).

For example, our `sample-device` above would send:

```
devices/sample-device/temperature/temperature → 12.07
devices/sample-device/humidity/humidity → 79
```

* `devices/#deviceId#/#nodeId#/#property#/set`: the device can subscribe to this topic if the property is *settable* from the controller, in case of actuators. 