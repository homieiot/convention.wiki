## Setup

**At first boot**

* The device sends a register HTTP request to the controller, containing its ID and what it does (e.g. temperature, shutters...)
* The controller responds with a password that the device must save

**At each boot**

* The device connects to the MQTT broker with its ID as the username and the password sent by the controller.
* It then sends a retained Last Will message to `devices/${ID}/state` with the payload `offline`
* It then sends a retained message to `devices/${ID}/state` with the payload `online`

## Running

### Report

The device report for example its temperature to `devices/${ID}/temperature/temperature`, and its shutter level to `devices/${ID}/shutters/level`. Note that the third identifier is the type of node sent when registering. Available types of nodes are available in the Wiki.

### Control

The device can subscribe to `devices/${ID}/#/set` to listen for orders.