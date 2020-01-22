This class represent a few methods to extract data from SQL table. 

_The SQL table is build from the following columns: _
* levelID - for the game scenario
* moves - for the moves the robot did in the game
* time - the time the user played 
* score - the score you've reached
* userID - for the user id that is playing
* logID - for the kml file.

In order to play via DB ,you must login in the beginning of the game with the line `Game_Server.login(you id number);` and start from level 0. To play the next level you must be able to meet the Following criteria for every scenario: 

<img width="202" alt="ביאור 2020-01-22 181012" src="https://user-images.githubusercontent.com/57687222/72911319-82370080-3d42-11ea-8acb-92566f519249.png">

The level of the DB are - {0 , 1, 3 , 5, 9 , 11 ,13 , 16 , 19 , 20 , 23}

_**Example of options for Data Information:**_

<img width="292" alt="חל" src="https://user-images.githubusercontent.com/57687222/72911510-e0fc7a00-3d42-11ea-85a7-1cbc228cb9aa.png">

