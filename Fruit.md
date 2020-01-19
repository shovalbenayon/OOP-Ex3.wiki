This class represents a single fruit initialized from the server.

### Object variables:

* Point3D pos: the fruit position on the graph.
* double value: the fruit value.
* int type: the fruit type. (1 for apple or -1 for android)
* edge_data edge: edge the fruit is sitting on.

_**Constructors and methods implemented:**_

* public Fruit(): empty constructor.
* public Fruit(String jsonSTR): initiate Fruit from a JSON string.
* public Fruit(String jsonSTR , DGraph g): initiate Fruit from a JSON string and get the graph to change the edge.
* public int getType(): returns the type of the fruit, can be 1 or -1.
* public Point3D getLocation(): returns the position of the fruit on the graph.
* public double getValue(): returns the value of the fruit.
* public edge_data getEdge(): returns the edge which this fruit is sitting on.
* public void setEdge(edge_data e): set edge to this fruit.

_**Example of Fruit:**_

`String s = "{\"Fruit\":{\"value\":14.3803,\"type\":1,\"pos\":\"5.4924857338,22.54324585493,0.0\"}}";`

`Fruit f = new Fruit(s);`