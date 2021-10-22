## Image Rcovery (Genetic)

For this first component of the project, an application must be developed that allows uploading images and recover some part of the image that has been deleted, using genetic algorithms. For the first step of the application the appplication should allow to load a complete image and allow to delete a segment of the image. 

The block that is removed from the image is a square or rectangle shape.

Once we have the image with the missing block, we must develop a genetic algorithm that tries to determine the shapes and colors of the missing block.

The application must show the best solution from every n generations. The value for n is defined by the user when the image is loaded. The user who decides when to advance to the result of the following n generations. The result of the previous iterations should be displayed on the screen.

Additionally, an XML file must be created where the information of the individuals of each
generation is stored. This file must be created for each generation.

For the genetic algorithm, the following concepts seen in class must be developed: genetic representation of individuals (possible solutions), fitness, selection, crossing, mutation and inversion. Implementation details of each of these are selected by the group considering a correct operation of the algorithm for the described problem.

## Rent a Car (Backtrcking)

The problem is that a user wants to rent a vehicle, but wants to rent it with the minimum gas tank capacity, using the Backtracking algorithm.

Given the above, an application must be developed which generates a graph with n vertices. Each vertex corresponds to a city and the value of the edges corresponds to the fuel consumption required to go from a city to another. The value of n is defined by the user before generating the graph. Communication between cities and value of the edges must be generated randomly. In each city the user can recharge the gas tank. 

The graph should be displayed on the screen with the respective value of the edges. The user selects two vertices and the application must determine the minimum capacity of the gas tank for the car you want to rent. The higher the capacity of the vehicle's gas tank, the higher the rental cost. For this reason the user wants to determine the minimum fuel tank capacity required for the selected trip.

If the user selects that he or she wants to go from city A to C, the answer is that the minimum capacity of the gasoline should be 50 because it is necessary to go from A to B and in B it would recharge for the 30 kilometers remaining. In the application, the decisions made by the Backtracking algorithm must be shown in the graph.