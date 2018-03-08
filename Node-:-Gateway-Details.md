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

#### Configuration

* [atim-agate-user][1] : Create or select an user access authorization for RestAPI Request

[1]: ./Config-node-:-AGATE-user