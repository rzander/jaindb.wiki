# Upload Data
Upload a new or existing object where {Id} is the identifier of the object.  
`http://{URL}/upload/{Id}`

Return value is the hash of the uploaded Object.

# Get full Data
Resolves the Blockchain with all hashed values and returns the full object in JSON Format.  
`http://{URL}/full?id={Id}[&index={revision}]`

`http://{URL}/full?{lookupId}={LookupValue}[&index={revision}]`

Example:

`http://server/full?name=NUC1&index=1`

# get differential between revisions
`http://{URL}/diff?id={Id}[&index={revision}]`  
`http://{URL}/diff?{lookupId}={LookupValue}[&index={revision}][&mode=0¦1]`  

>Diff Modes: Mode 0 returns the full object; Mode 1 returns in [jsondiffpatch](https://github.com/benjamine/jsondiffpatch) format  

Example:  
`http://server/diff?%23Name=NUC1&index=1`

# Query Data
`http://{URL}/query?OS.Caption,OS.Version&$select=%23Name,_inventoryDate`

## Query Data including History
`http://{URL}/queryAll?OS.Caption,OS.Version&$select=%23Name,_inventoryDate`

# Search
`http://{URL}/search?{free text}&$select=%23Name`

# Show History
Get all index,timestamp and hashid for a specific device.  
`http://{URL}/history?id={Id}[&index={revision}]`

`http://{URL}/history?{lookupId}={LookupValue}`


# Export
Eports all blocks of all blockchains and upload to another JainDB. This is required if something does chain on the blockchain logic or if you want to change the hash algorythm etc.    
`http://{URL}/export?url={URL encoded target URL}[&remove={Jpath;Jpath}]`

To remove objects during export, the "remove" option can be used to specify a JPath of an Object or Attribute. 

