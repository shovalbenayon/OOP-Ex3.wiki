This class is the Automauc play that's implements a basic algorithim for collect fruits. The class is finding the best fruit and by this result find the shortest path.

_**Constructors and methods implemented:**_

* `public static ArrayList<Fruit> getGameFruits(ArrayList<Fruit> fruitsCol, DGraph dGraph, game_service Game)` - Insert to Fruits Collection the fruits in the game.
* `public static Fruit findBestFruit(ArrayList<Fruit> FruitsCol)` - Find the most valuable Fruit.
* `public static ArrayList<Fruit> removeBest(ArrayList<Fruit> fruitsCol, game_service Game, Fruit fruit)` - remove the best fruit
* `public static game_service moveRobots(game_service game, List<Fruit> fruits)` - This method moves the robot
* `public static int getNext(ArrayList<Fruit> fruitsCol, DGraph dGraph, game_service Game, int source)` - find the next node to go to
* `private static edge_data ClosestEdge(int robotPos, List<Fruit> fruits)` - This method finds the closest edge to a fruit
