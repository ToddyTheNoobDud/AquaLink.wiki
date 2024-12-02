# Well, well, well, our good old node
+ There are 2 types of node, (nodeMap and Node)

# node (aqua.nodes)
- Used for: console.log events, Don't support map, some, etc methods
Will return

+ autoResume
+ connected 
+ host
+ info
+ lastStats
+ name
+ password
+ penalties
+ port
+ reconnectAttemped
+ reconnectTimeout
+ reconnectTries
+ regions
+ rest
+ restUrl
+ restVersion
+ resumeKey
+ resumeTimeout
+ secure
+ sessionId
+ stats
+ ws
+ wsUrl

# nodeMap (aqua.nodeMap)
- Used for stats, map, some, etc (has map support, some, flat, etc)
- use as Array.from(client.aqua.nodeMap.values())
- Will return evertything from Node,
- Example usage: nodes.map((node) => console.log(node.stats.players)
