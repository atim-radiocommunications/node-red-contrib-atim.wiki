## atim-find-product ![AGATE only](http://b.repl.ca/v1/AGATE-only-blue.png)

![](https://github.com/atim-radiocommunications/node-red-contrib-atim/blob/master/docs/images/nodes/atim-find-product/atim-find-product.png)

This node add attribute <code>product</code> as product's name to the current <code>msg.payload</code> send through **input**. 

The node uses AGATE **RestAPI** to find **Profile's name** of device into LoRaWAN Network Server and applied it into `product` attribute

#### Configuration

* [atim-agate-user][1] : Create or select an user access authorization for RestAPI Request

[1]: ./Config-node-:-AGATE-user