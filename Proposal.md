Maze Algorithms 

Background: 

I plan to use a mazes to generate visualizations of graph traversal algorithms.  

Functionality: 

The mazes will use graph traversal algorithms to both generate and solve mazes. Specifically, I am interested in dfs, bfs, dijesktra’s and a*. 

The user will be able to choose which algorithm they wish to construct the maze, as well as which they wish to solve it. The project will also keep track of the run time for each algorithm. 

Technologies: 

I will use javascrpt and canvas for this project. Canvas will be necessary for drawing the mazes. 

Architecture: 

I will a have component for a grid that contains the maze, and cell components for each point on the grid.  

The state of the components will be controlled by scripts for building and solving mazes. Each algorithm will have its own file for generating and solving mazes, and there will be general utility files that handle functionality that is common to different algorithms to keep code dry. 

Timeline: 

Day 1: 
-Make sure i understand all the algorithms I’m going to implement 
-Get canvas and modules installed 
-Create entry file 
-Render grid and cells with canvas 
-make skeletons for maze generators, and start buidling them if time permits 

Day 2: 
-Implement maze generators and make sure they render as expected 
-Add methods to cell, grid, and utility files as needed 

Day 3: 
-Implement maze solver algorithms 
-Same as above 
Day 4: 
-Style the front end more, ensuring that the project is easy to intuitive to interact with 
-Make buttons for maze generators and maze solvers 

Bonus: 
-make an option for the user to solve the maze herself
