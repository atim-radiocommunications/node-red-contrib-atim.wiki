## atim-list-downlinks ![AGATE only](http://b.repl.ca/v1/AGATE-only-blue.png)

![](https://github.com/atim-radiocommunications/node-red-contrib-atim/blob/master/docs/images/nodes/atim-list-downlinks.png)

This node provides list of pendings downlinks in FIFO stack of **AGATE** LoRaWAN Network Server and send `msg.payload.downlinks` as _JSON Array[]_ through `output` :
* `downlinks` : JSON Array [] :
  * JSON Object {} : 
     * `datetime` : String : Date time of downlink (UTC+0)
     * `devaddr` : String : Address (DevAddr) of LoRaWAN device 
     * `frid` : String : Unique ID of downlink
     * `txdata` : JSON Object {} :
        * `data` : String : Hex value of pending downlink
        * `port` (Optional) : Number

The node uses AGATE **RestAPI** to find **Downlinks list** in LoRaWAN Network Server.

#### Configuration

* [atim-agate-user][1] : Create or select an user access authorization for RestAPI Request

[1]: ./Config-node-:-AGATE-user

#### Example `msg.payload`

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
