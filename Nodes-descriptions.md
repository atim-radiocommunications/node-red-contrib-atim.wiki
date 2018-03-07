## atim-find-product ![AGATE only](http://b.repl.ca/v1/AGATE-only-blue.png)

![](https://github.com/atim-radiocommunications/node-red-contrib-atim/blob/master/docs/images/nodes/atim-find-product.png)

This node add attribute <code>product</code> as product's name to the current <code>msg.payload</code> send through **input**. 

The node uses AGATE **RestAPI** to find **Profile's name** of device into LoRaWAN Network Server and applied it into `product` attribute

#### Configuration

* [atim-agate-user][4] : Create or select an user access authorization for RestAPI Request

## atim-gateway-details ![AGATE only](http://b.repl.ca/v1/AGATE-only-blue.png)

![](https://github.com/atim-radiocommunications/node-red-contrib-atim/blob/master/docs/images/nodes/atim-gateway-details.png)

This node add the followings attributes to the current <code>msg.payload.best_gw</code> send through **input** :
* `gps`
  * `altitude`
  * `latitude`
  * `longitude`
* `ip`
* `description`

The node uses AGATE **RestAPI** to find **Gateway's details** LoRaWAN Network Server and applied it.

#### Configuration

* [atim-agate-user][4] : Create or select an user access authorization for RestAPI Request

## atim-list-downlinks ![AGATE only](http://b.repl.ca/v1/AGATE-only-blue.png)

![](https://github.com/atim-radiocommunications/node-red-contrib-atim/blob/master/docs/images/nodes/atim-list-downlinks.png)

## atim-agate-user ![AGATE only](http://b.repl.ca/v1/AGATE-only-blue.png)

![](https://github.com/atim-radiocommunications/node-red-contrib-atim/blob/master/docs/images/nodes/atim-agate-user.png)

## atim-parser

![](https://github.com/atim-radiocommunications/node-red-contrib-atim/blob/master/docs/images/nodes/atim-parser.png)

## atim-custom-product

![](https://github.com/atim-radiocommunications/node-red-contrib-atim/blob/master/docs/images/nodes/atim-custom-product.png)

## atim-custom-frames-collection

![](https://github.com/atim-radiocommunications/node-red-contrib-atim/blob/master/docs/images/nodes/atim-custom-frames-collection.png)

[1]:#atim--find--product
[2]:#atim--gateway--details
[3]:#atim--list--downlinks
[4]:#atim--agate--user
[5]:#atim--parser
[6]:#atim--custom--product
[7]:#atim--custom--frames--collection