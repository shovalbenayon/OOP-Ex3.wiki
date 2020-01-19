This class represents the gui graph that we initalize , and the game on the graph.

_**Object Fields:**_

* `private game_service myGame;` - The game to get information
* `private int gameNumber;` - Save the game scenario
* `private DGraph dGraph = new DGraph();` - the graph
* `private Graph_Algo graph_algo = new Graph_Algo();` - Algo graph to get the algorithms
* `private ArrayList<Fruit> FruitsCol = new ArrayList<>();` - The fruit collection

* `private final int X_RANGE = 1500;`- The x range
* `private final int Y_RANGE = 900;` - the y range
* `private JButton moveButton = new JButton("Move Robot");` - the move button 

**Threads**
* `private Thread MoveRobotManual;` 
* `private Thread placeRobotsManual;`
* `private Thread placeRobotsAuto;`
* `private Thread moveRobotAuto;`

**Images**
* `private BufferedImage appleImage;`
* `private BufferedImage androidImage;`
* `private BufferedImage robotImage;`
* `private BufferedImage byeImage;`
* `private Image backgroundImage;`

* `private int robotsNum = 0;`
* `private int robotsCounter = 0;`
* `private int gameScore = 0;`
* `private int MovesCounter = 0;`

* `private boolean autoGame = false;`
* `private boolean IntialFlag = false;`

* `private KML_Logger log;`

_**Constructors and methods**_
* `public void InitGui()` - Init the frame
* `public MyGameGUI()` - Constructor for starting the game
* `public void paint(Graphics g)` - paint the graph
* `    private double scale(double data, double r_min, double r_max, double t_max)` - method to scale every dot to the frame

_Getting the minimum and maximum of X and Y :_

* `private double getMinX(Collection<node_data> nodes)` 
* `private double getMinY(Collection<node_data> nodes)` 
* `private double getMaxX(Collection<node_data> nodes)` 
* `private double getMaxY(Collection<node_data> nodes)`
* `private void Threads()` - Function of all threads 
* `private void findNodes(String s)` - find the nodes for kml

<img width="751" alt="‏‏לכידה" src="https://user-images.githubusercontent.com/57687222/72686626-56780880-3aff-11ea-872e-fe86ffccaee3.PNG">

