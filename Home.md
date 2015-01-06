# Evolving Maps 
## Olivier van Holthe tot Echten

Coloring maps is about distinguishing the different areas of a specific map (like te countries of for example Europe). Preferably this is done with as few colors as possible to keep the map as clear as possible, while keeping in mind that adjacent countries/areas should have different colors to keep them distinguished. There are multiple algorithms to get to a solution in which the coloring of the map satisfies these conditions. One of the more interesting is a genetic algorithm. It is not the fastest solution to the problem (at least not for most land maps), but application of this kind of algorithm on this particular problem shows clearly how the process works and indicates the wide applicability of genetic algorithms. The purpose of this project is to make a lucid visualization of how a genetic algorithm operates to color a map given the initial condition that no adjacent countries can have the same color. 

## Sketch of the application
The application will show something that looks like some sort of movie, in which the viewer can see a map changing the color of its particular areas. The movie starts out with a random colored map and will show the steps of the genetic algorithm, altering the coloring of the map. This is done by drawing a second map and then visualizing taking one half of one map and one of the other, putting them together to form a new map. After this mutation is shown by changing the color of a few areas according to the algorithm and start over again. One can thus literally see the map evolve. This process continues until a coloring is reached that satisfies the conditions.

## Data, platform and API's
There is not much data needed to start the project. I will probably use an svg-map of Spain for the visualization. the only data needed then is a list of counties of Spain and a dictionary containing the counties as keys and all their neighboring counties as values. All of this should be perfectly doable in HTML, Javascript and CSS. For the actual visualization D3 and Datamaps will be used.  

## Planning
The first part of the project will be to make a proper visualization of the country in D3. Then I will continue with implementing the genetic algorithm in Javascript and as a final stage I have to visualize the coloring of the map and the evolution of it. 

# Challenges
Potential problems might occur in the actual implementation of the genetic algorithm in Javascript. In Python this was well achievable, but my Python skills are certainly a lot better than my JS-skills. Once it works however, visualizing everything with D3 should not be too difficult. 
