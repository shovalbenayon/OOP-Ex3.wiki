This class allows the graph, robots, and fruits to be exported to a KML file using DOM Parser, all graphs are in the Ariel environment, allows for timely presentation of the robots movement and fruit eating.
at every end of each game a message will pop and ask the user if he want to save to kml file, the file will save to the data folder in the project.

_**Object Fields:**_

* String name; - Name for the Kml
* StringBuilder content; - the content to write
* String NodeStyle = "node"; - Node style 
* String AndroidStyle = "fruit-android"; - android style
* String AppleStyle = "fruit-apple"; - apple style
* String RobotStyle = "robot"; - robot style

_**Constructors and Methods:**_

* `public KML_Logger(String name)` - Initiate the beginning of the Kml
* `private void addPlaceMark(String type, String pos)` - Adding PlaceMark
* `public void addRobotPlaceMark(String pos)` - Adding Robot PlaceMark
* `public void addFruitPlaceMark(int type, String pos)` - Adding fruit PlaceMark
* `public void addNodePlaceMark(String pos)` - Adding Node PlaceMark
* `public void closeDocument()` - Writing the document and adding the finish

_**Example of Kml in earth**_

<img width="884" alt="ביאור 2020-01-19 fjfj" src="https://user-images.githubusercontent.com/57687222/72686101-88866c00-3af9-11ea-8a7f-5f36130e7f6d.png">
