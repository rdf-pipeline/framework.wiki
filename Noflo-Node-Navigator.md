The noflo-server's develop branch includes an alternative interface to view the nodes in the pipeline. This can be found at the /node/ path. From here are links to each of the nodes present in the pipeline. Use the following query strings to change the view of each node. Each of them include support for a vnid parameter to choose which output state should be included in the result.

?view to see an html representation of the node, vnid is optional

?output to see the json representation of the node's output state, vnid is required

?data to see the json representation of the node's output state data, vnid is required