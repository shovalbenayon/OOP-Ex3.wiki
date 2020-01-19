This class represents a robot in 'The Maze Of Waze' game, which holds data from the game server.

<img width="72" alt="ביאור 2020-01-19 194956" src="https://user-images.githubusercontent.com/57687222/72685661-e2d0fe00-3af4-11ea-82ec-79343fbcca4b.png">

_**Object Fields:**_

* int id: holds the robot's ID.
* double speed: holds the robot's speed
* int source: the source node the robot is coming from.
* int destination: the destination node the robot is going to.
* Point3D pos: the robot's position on the graph.

_**Constructors and methods implemented:**_

* public Robot(): empty constructor.
* public Robot(String json): initiate a robot from json.
* public int getID(): returns the ID of the robot.
* public Point3D getPos(): returns the location of the robot on the graph.
* public int getSrc(): returns the source node of the robot.
* public int getDest(): returns the destination node of the robot.
* public double getSpeed(): returns the current speed of the robot.

_**Example of Robot:**_

`String s = "{\"Robot\":{\"id\":3,\"value\":14.54,\"src\":5,\"dest\":9,\"speed\":4.0,\"pos\":\"43.21,440.30,0.0\"}}";`

`Robot r = new Robot(s);`