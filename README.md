# Automata

## Conway’s Game of Life
Conway’s game of life is a cellular automaton program created by mathematician John Horton Conway. The game starts with an initial state, with evolutions occurring in discrete time steps. Each cell evolves depending on the conditions of its Moore neighborhood (shown below).

<p align="center">  
  <img src="/images/mooreNeighborhood.png" width="300">
</p>

## Rules
1. Any live cell with fewer than two live neighbours dies, as if by underpopulation.
2. Any live cell with two or three live neighbours lives on to the next generation.
3. Any live cell with more than three live neighbours dies, as if by overpopulation.
4. Any dead cell with exactly three live neighbours becomes a live cell, as if by reproduction.
> At any given generation, a cell is either live or dead. I.E, filled in or blank.

These simple rules create complex 'beings' that form and interact. Try it out with the link
> https://playgameoflife.com/

## Rule 110

<p align="center">  
  <img src="/images/rule110.gif" width="500">
</p>

Incredibly, rule 110 is Turing-complete

### A great short introduction into cellular automata:
> https://www.youtube.com/watch?v=W1zKu3fDQR8

### To experiment with all the different rules:
> https://davidfreeborn.github.io/cellular-automaton-explorer/

### Similarly, 3D automata demonstrator:
> https://williamyang98.github.io/3D-Cellular-Automata/

# As it relates to nature

The reason cellular automata is studied almost as its own sub-discipline of computer science is because of the incredible connections it exposes. We have observed that the patterns emerging from simple rules can be found in nature. This naturally raises the question of whether our own universe is governed by similar rules; if so, who, if anyone or anything, is the programmer?
<p align="center">  
  <img src="/images/rule30.png" width="400">
</p>
<p align="center">  
  <img src="/images/Textile_cone.JPG" width="400">
</p>

Stephen Wolfram (who might sound familiar if you've ever used his Wolfram|Alpha) certainly thought so. So much so that he wrote a 50 thousand page book about it called _A new Kind of Science_, where he argues that simple rules govern the universe, and that the causality of complexity is much simpler than we have believe. 
I would also like to mention his principle of computational equivalence and computational irreducibility, but those are both their own can of worms.

# Computational Modeling

If we were to assume that these simple rules do govern nature, the next natural step would be to try and model or simulate natural phenomena.

### Reaction–diffusion
We have modeled the process of reaction–diffusion in chemistry, which is the coupled process where substances transform into one another while at the same time spreading out into space.
The way this is done programmatically can be seen on the Github repository's README.
> https://jasonwebb.github.io/reaction-diffusion-playground/

### Flocks
This phenomena can we observed in fish schools and bird flock flying patterns. It can be implemented relatively simply.
Take a moment to read about how each slider affects the cells.
> https://eater.net/boids

### (Almost) Everything else
NetLogo Web allows you to explore many, many models, learn about them, and even see the code. 
> https://netlogoweb.org/launch#https://netlogoweb.org/assets/modelslib/Sample%20Models/Biology/Wolf%20Sheep%20Predation.nlogox
