## Table

|**_Name_**|**_Playing vs AI_**|
|----------|-------------------|
|Description|After opening the app, user sees many options to choose from. He chooses "training" and "Player vs AI" |
|Starting conditions|Opening the app.|
|The result|User is able to play a game against AI and have fun.|
|Input|User moves the pieces around or chooses to place a piece on the board.|
|Output|User sees his moves as well as the AI's.|

### Action flow
|  No.| Actor action |  System's response |
|-----|--------------|-------------------|
|  1  |Open app      |                   |
|  2  |              | Show main menu    |
|  3  |Click "Training"|                 |
|  4  |              |Show training submenu|
|  5  |Click "Player vs AI"|             |
|  6  |              | Open up a game vs AI|
|  7  |Move player's piece  |                   |
|  8  |              | Move AI's piece   |
| ... |              |                   |
|  n  | Kill AI's king piece |           |
| n+1 |              | Show "You are the winner" message |

### Use case diagram
![](https://github.com/SpringsStudio/Bortz/blob/master/plan/usage/UsecaseDiagram.png)

### Sequence diagram
![](https://github.com/SpringsStudio/Bortz/blob/master/plan/UML/SequenceDiagram.png)