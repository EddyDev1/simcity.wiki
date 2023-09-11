Functionality

![SimCity (1)](https://github.com/EddyDev1/simcity/assets/125836816/afd81078-3357-4fcd-9847-8149c88f33fa)

Old functionality as well as:
Test if power-lines actually connect to a power plant
Adding certain types of structures commonly found within residential areas. Things like houses, apartments, mobile homes, etc
Predict the type of politics one would have in a region based on their surroundings, and calculate the outcome of elections
Have a certain quota of goods that must be met otherwise the function stops.
Simulate pollution spread via wind


Data Storage

Individual cells will be stored in a Cell struct loosely defined as follows
Struct ActiveCell
{
      cell type (‘R’, ‘C’, ‘I’)
      population
      next to power
      number of adjacent cells
      adjacent cell population
      pollution level
      cell position
}

Each cell group will be stored in a linked list that orders it from highest priority to lowest priority. That priority gets updated each time iteration

The region as a whole will be stored in a 2D vector

Variables will need to be shared between all cells. That will be handled either by scope or passing the needed variables to the necessary functions. These variables are:
Has a change occurred this step
Total population
Total available/unemployed population
Total goods
Total pollution
 

File Organization

Residential .cpp/.h (subject to change)
.h will be implemented in industrial, commercial, and main
Residential - updates info in ‘R’ cells with many functions
Person - stores name, where they work, zone, etc
Persons - takes person and incorporates them into data structure 

Industrial .cpp/.h
Commercial .cpp/.h
Pollution .cpp/h



Res info (Done)
Take pic lucid
Purpose - generate population for sim that can then be used for other means within the sim
Data storage - linked list and queue
Function - Elaborate on all functions especially the main ones
Include any code or images if necessary
Res PROJECT 2 OPTION 1
makeShelter() will create one of possibly 3 shelter options. a person will be added to said structure until it is full then it will move on to another structure. The generation of the shelter will be random

Predicting the type of politics one would have in a region based on their surroundings, and calculating the outcome of elections (Pranitha):
Commercial and Industrial cells are assumed to be republic dominant and Residential cells are assumed to be more democratic dominant.
The dimensions according to which the city should split up into multiple regions are decided based on the size of the city.
Each region in the city is classified as either a republican region or a democratic region, based on whether there are more republican dominant cells or democratic dominant cells.
The outcome of the elections is decided by comparing the number of republic regions to the number of democratic regions, and the party with a higher number of regions in their favor ultimately wins the elections.
Note: The criteria for a cell being democratic or republic might change in the future, to make the elections fairer.

Pollution
Purpose: Simulate pollution spread within city
Data storage: Only modifies existing variables through a passed vector
Functions:
updatePollution: Updates cell pollution to be equal to cell population
pollutionSpreadSrc: Spreads pollution from source (industrial) cells
pollutionSpreadAdj: Spreads pollution from non-industrial cells to other non-industrial cells
pollutionSpreadWind: Uses RNG to determine a wind direction and strength, and spreads pollution based on those factors
sumPollution: Calculates the total amount of pollution within a given region, and returns the sum

