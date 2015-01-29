# Evolving Maps 
## Olivier van Holthe tot Echten

Coloring maps is about distinguishing the different areas of a specific map (like te countries of for example Europe). Preferably this is done with as few colors as possible to keep the map as clear as possible, while keeping in mind that adjacent countries/areas should have different colors to keep them distinguished. There are multiple algorithms to get to a solution in which the coloring of the map satisfies these conditions. One of the more interesting is a genetic algorithm. It is not the fastest solution to the problem (at least not for most land maps), but application of this kind of algorithm on this particular problem shows clearly how the process works and indicates the wide applicability of genetic algorithms. The purpose of this project is to make a lucid visualization of how a genetic algorithm operates to color a map given the initial condition that no adjacent countries can have the same color. 

## Definitions 
#### Population
The population consists of a certain amount of randomly colored maps.
#### Parents
The parents are the two maps with highest fitness within the current population.
#### Child
A child is the combination of half of the coloring of parent 1 (chosen randomly) and half of the coloring of parent 2, effectively creating a new map with different coloring. 
#### Generation
The generation is the number of cycles the algorithm has gone true. It corresponds to the most recent population produced. 
#### Fitness
The fitness of a map is determined by the amount of collisions occurring. Collisions are defined as two adjacent regions having the same color. 

## Sketch of the application
The application will show something that looks like some sort of movie, in which the viewer can see a map changing the color of its particular areas. The movie starts out with a random colored map and will show the steps of the genetic algorithm, altering the coloring of the map. This is done by drawing a second map and then visualizing taking one half of one map and one of the other, putting them together to form a new map. After this mutation is shown by changing the color of a few areas according to the algorithm and start over again. One can thus literally see the map evolve. This process continues until a coloring is reached that satisfies the conditions.

## Platform and API's
I will be working in the environment of HTML, Javascript and CSS. For the actual visualization D3 and Datamaps will be used.  

## Data
- A country and a list of its provinces/counties (or in case of a part of the world map used: a list of countries). The entries in the list should correspond to the id's given to the regions in the html parts. This makes mapping from this list to the actual visualization easier. 
- A library containing all regions of the map as keys and all the adjacent regions of a particular key as its values. 

## Planning
The first part of the project will be to make a proper visualization of the country in D3. Then I will continue with implementing the genetic algorithm in Javascript and as a final stage I have to visualize the coloring of the map and the evolution of it. 

## Challenges
Potential problems might occur in the actual implementation of the genetic algorithm in Javascript. In Python this was well achievable, but my Python skills are certainly a lot better than my JS-skills. Once it works however, visualizing everything with D3 should not be too difficult. 

## Minimal Valid Product (MVP)
The MVP for this project would be an animation that shows how a genetic algorithm works and how the problem it is applied upon develops. The sequence of images would be as follows: two parents out of a population are shown, then cut in half and these halves are put together. Under the hood a whole new generation is created of which two individual are then chosen and displayed, starting the whole system all over again. Alongside the animation, there should be displayed what generation is shown and how the fitness of the map is developing.
 
![](https://github.com/ovanholthe/Images/raw/master/parents.png) 

Step 1

![](https://github.com/ovanholthe/Images/raw/master/reproduction.png)

Step 2

![](https://github.com/ovanholthe/Images/raw/master/child.png) 

Step 3

## Optional implementations 
- Possibility for the user to change parameters in the genetic algorithm. 
- Smooth transitions between images using the transition functions of D3.  

## Result
The result of the project is an operational website, that gives an explanation about the mechanism of a genetic algorithm applied on the map-coloring problem. Several animations are shown, including one that shows step by step how new individuals are formed. 
![](https://github.com/ovanholthe/Images/raw/master/sa1.png)