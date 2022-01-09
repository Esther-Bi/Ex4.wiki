# Classes explanations:
### 1. Pokemon:
**value:** value of pokemon <br>
**type:** if src < dest then type > 0 and if dest < src then type < 0 <br>
**x:** x location of pokemon <br>
**y:** y location of pokemon <br>
**color:** number of color according to type <br>
**src:** node id of the edge node source the pokemon is on <br>
**dest:** node id of the edge node destination the pokemon is on <br>
<br>
### 2. Pokemons:
**pokemon_list:** list that containes all pokemons of the game <br>
<br>
### 3. Agent:
**id:** agent's id
**value** 
**src:** node id of the edge node source the pokemon is on <br>
**dest:** node id of the edge node destination the agent is on <br>
**speed:** agent's speed
**x:** x location of agent<br>
**y:** y location of agent<br>
**node_tasks:** list og nodes that the agent is about to go to <br>
**path:** initialized with 0, changes when list of tasks chamges <br>
**curren:** if dest is -1, current is the real node id that the agent is on <br>
<br>
***functions:***<br>
* _init:_  initializing a Agent.<br>
* _add_task:_  add nodes to list of tasks.<br> 
* _remove_task:_  removes the first node from tasks.<br>
* _already_taken:_  checks if the agent is already going to the pokemon edge.<br>
* _next_node:_  return the first node in tasks.<br> 

### 4. Agents:
**agent_dict:** dictionary by agents id that saves all agents of the game <br>
<br>
***functions:***<br>
* _change_values:_  updates values of all agents according to their id numbers. <br>

### 5. client:
class of the lecturer.. <br>
starts and stops the game ext..<br>
<br>

### 6. GUI:
responsible of showing all data and run the algorithm.<br>
<br>

### 7. GUI_draw:
**opening_background:** image for opening background <br>
**agent:** image for agent <br>
**pokemon1:** image for pokemon from color 1 <br>
**pokemon2:** image for pokemon from color 2 <br>
**background:** image for background <br>
**graph:** graph of the gane <br>
**algo_graph:** graph that algorithms can be used on <br>
**screen:** screen features from the user <br>
<br>
***functions:***<br>
* _draw_opening_background_<br>
* _draw_background_<br>
* _draw_pokemons_<br>
* _draw_agents_<br>
* _draw_nodes_<br>
* _draw_edges_<br>
* _algo:_ runs the game lgorithm. the algorithm is greedy. for each pokemon that is not taken yet, according to it's value, the algorithm will add it to the agent that will get to him as quick he can at the end of his tasks.<br>
* _next_edge:_ applies for the agent to move to the next edge. <br>
* _check_events:_ checks for events from the user like exit, stop or start.<br>
* _start_button_<br>
* _stop_button_<br>
* _timer_window_<br>
* _moves_window_<br>
* _grade_window_<br>
<br>