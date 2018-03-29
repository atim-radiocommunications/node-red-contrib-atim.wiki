## atim-parser

![](https://github.com/atim-radiocommunications/node-red-contrib-atim/blob/master/docs/images/nodes/atim-parser/atim-parser.png)

This node add attribute `channels` as array of channel decoded / parsed from raw data message, to current input message. The decoder send `msg.payload.channels` as _JSON Object{}_ through `output` :
* `channels` : JSON Object{} :
  * `"CHANNEL_NAME"` : JSON Object {} : 
     * `unit` : String : Channel's unit.
     * `values` : JSON Array [] :
         * JSON Object{}:
            * `datetime` : String : Date time of value
            * `raw_value` : String : Parsed data from Hex value without computing
            * `decoded_value` : Int: Decoded value
         * JSON Object{}
         * ..


#### Configuration

The node uses 2 detection modes either **Automatic** or **Manual**

* Detection : 
    * Automatic 
    * Manual 
        * Product : Enforce specific decoder selecting a product in the list, or choose _Custom_ field to make your own device :
             * TH1
             * TM2D
             * ...
             * Custom :
                 * Custom : [atim-custom-product][1] : Create or select your own made custom product 
 
[1]: ./Config-node-:-Custom-product

#### Minimum required input values

* `msg.payload`: JSON Object {} :
   * `product`: String : This field is required if **Automatic mode** is selected
   * `data`: String
       * _e.g : "4300BAFC7856"_

#### Output example : `msg.payload`
```json
{
   "downlinks":[
      {"datetime":"2018-03-07T15:15:08Z",
       "devaddr":"00A435B5",
       "frid":"1519AC38889A7370",
       "txdata":{
           "data":"ABCD",
           "port":12
        }
      }
   ]
}
```
#### Flow example
> Get list of pendings downlinks with refresh each 5 seconds

![](https://github.com/atim-radiocommunications/node-red-contrib-atim/blob/master/docs/images/nodes/atim-list-downlinks/flow_atim-list-downlinks.jpg)

* First, create **inject** node and set up : 
    * JSON Payload with following content : `{}`
    * Check _Inject once after 0.1 seconds, then_
    * Repeat _Interval_
    * every _5 seconds_
* Create **atim-list-downlinks** node, wired with previous node and set up
    * Auth :  _Add new atim-agate-user_ and press pencil icon
    * Please fill forms with the same credentials than **AGATE** LoRaWAN Network server
        * Default : Username is **admin** / Password is **admin**
* Add the last node : **debug** and wired with previous node


```json
[{"id":"5ccfd824.f2cb68","type":"tab","label":"atim-list-downlinks","disabled":false,"info":""},{"id":"8d257e36.82502","type":"debug","z":"5ccfd824.f2cb68","name":"","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"false","x":730,"y":200,"wires":[]},{"id":"5630e050.0f59e","type":"atim-list-downlinks","z":"5ccfd824.f2cb68","user":"4827ca9d.d55f84","x":510,"y":200,"wires":[["8d257e36.82502"]]},{"id":"f5bceec1.2a199","type":"inject","z":"5ccfd824.f2cb68","name":"","topic":"","payload":"{}","payloadType":"json","repeat":"5","crontab":"","once":true,"onceDelay":0.1,"x":310,"y":200,"wires":[["5630e050.0f59e"]]},{"id":"4827ca9d.d55f84","type":"atim-agate-user","z":"","name":"ogate","password":"ogate"}]
```