There are three collections in this database. 
* devices
* links
* graphServers

### devices
Example:

    { 
    "_id" : "35546", 
    "link" : "39894", 
    "graphServer" : "14999" 
    }

### links
Example: 

    {
    "_id" : "80585",
	"nodeA" : "10309",
	"nodeB" : "54577",
	"graphServerB" : "6833",
	"graphServerA" : "6833",
	"deviceA" : "71680",
	"deviceB" : "48563"
    }

### graphServers
Example:

    {
	"_id" : "31118",
	"found" : {
		"zone" : "2469"
	},
	"ipBlackList" : [
		"10.139.126.7",
                ...
		"savassona.guifi.net"
	],
	"devices" : [
		"16253",
		"76623",
                ...
		"17393"
	],
	"ip" : null
    }
