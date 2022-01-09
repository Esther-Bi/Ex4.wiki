Our algorithm is a greedy algorithm.<br>
Each agent has a list of vertices that he has to go through and between them there are pokemons.<br>
At each receiving of pokemons it is checked if the edge of the pokemon is already on a list of one of the agents.<br>
If not, we will look for the shortest path from each last vertex in the list of each agent to the pokemon's source vertex.<br>
We will add the short path to the to-do list of the agent who took the shortest time.<br>
This way we will make sure that each pokemon will be associated with an agent who will pick him up as soon as he completes his missions.<br>