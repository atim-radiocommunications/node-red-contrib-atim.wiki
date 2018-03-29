## atim-gateway-details ![AGATE only](http://b.repl.ca/v1/AGATE-only-blue.png)

![](https://github.com/atim-radiocommunications/node-red-contrib-atim/blob/master/docs/images/nodes/atim-gateway-details/atim-gateway-details.png)

This node add the followings attributes to the current <code>msg.payload.best_gw</code> send through **input** :
* `gps`
  * `altitude`
  * `latitude`
  * `longitude`
* `ip`
* `description`

The node uses AGATE **RestAPI** to find **Gateway's details** LoRaWAN Network Server and applied it.

#### Minimum required input values

* `msg.payload.best_gw`: JSON Object {} :
   * `mac`: String
       * _e.g : "B827EBFFFEA4ABCD"_

#### Configuration

* [atim-agate-user][1] : Create or select an user access authorization for RestAPI Request

[1]: ./Config-node-:-AGATE-user

## Examples

#### Input example : `msg.payload`
> From MQTT subscription to AGATE Connector

```json
{
    "all_gw": [{
        "lsnr": 11.8,
        "mac": "B827EBFFFEA4ABCD",
        "rssi": -38
    }],
    "battery": 238,
    "best_gw": {
        "lsnr": 11.8,
        "mac": "B827EBFFFEA4ABCD",
        "rssi": -38
    },
    "codr": "4/5",
    "data": "3201000000000734",
    "datetime": "2018-03-08T09:32:39Z",
    "datr": "SF12BW125",
    "devaddr": "00A435B5",
    "deveui": "70B3D59BA000602A",
    "fcnt": 3428,
    "freq": 868.3,
    "port": 5
}
```

#### Output example : `msg.payload`
```json
{
    "all_gw": [{
        "lsnr": 11.8,
        "mac": "B827EBFFFEA4ABCD",
        "rssi": -38
    }],
    "battery": 238,
    "best_gw": {
        "lsnr": 11.8,
        "mac": "B827EBFFFEA4ABCD",
        "rssi": -38,
        "gps": {
            "altitude": 1100,
            "latitude": 45.0513907820376,
            "longitude": 5.545844132900243
        },
        "description": "BE3",
        "ip": "127.0.0.1"
    },
    "codr": "4/5",
    "data": "3201000000000734",
    "datetime": "2018-03-08T09:32:39Z",
    "datr": "SF12BW125",
    "devaddr": "00A435B5",
    "deveui": "70B3D59BA000602A",
    "fcnt": 3428,
    "freq": 868.3,
    "port": 5
}
```
#### Flow example
> Add gateway details into current `msg.payload` from MQTT subscription

![](https://github.com/atim-radiocommunications/node-red-contrib-atim/blob/master/docs/images/nodes/atim-gateway-details/flow_atim-gateway-details.jpg)

* First, create **mqtt (input)** node and configure it with broker's informations and topic: 
* Create **atim-gateway-details** node, wired with previous node and set up :
    * Auth : _Add new atim-agate-user_ and press pencil icon
    * Please fill forms with the same credentials than **AGATE** LoRaWAN Network server
        * Default : Username is **admin** / Password is **admin**
* Add the last node : **debug** and wired with previous node
* Deploy !


```json
[{"id":"3950097f.4b7016","type":"tab","label":"atim-gateway-details","disabled":false,"info":""},{"id":"b10f2a80.2f0e68","type":"mqtt in","z":"3950097f.4b7016","name":"","topic":"out/#","qos":"2","broker":"d4c6dc9e.35d07","x":290,"y":140,"wires":[["fade8cf.1875b7"]]},{"id":"fade8cf.1875b7","type":"atim-gateway-details","z":"3950097f.4b7016","user":"4827ca9d.d55f84","x":500,"y":140,"wires":[["84fc8d37.d153"]]},{"id":"84fc8d37.d153","type":"debug","z":"3950097f.4b7016","name":"","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"false","x":710,"y":140,"wires":[]},{"id":"d4c6dc9e.35d07","type":"mqtt-broker","z":"","name":"","broker":"127.0.0.1","port":"1883","clientid":"","usetls":false,"compatmode":true,"keepalive":"60","cleansession":true,"willTopic":"","willQos":"0","willPayload":"","birthTopic":"","birthQos":"0","birthPayload":""},{"id":"4827ca9d.d55f84","type":"atim-agate-user","z":"","name":"ogate","password":"ogate"}]
```