* Represents the game which uses our algorithm to catch the pokemons.

### Classes
**-Ex2:** Represents the pokemon game. 
In this class we wrote our algorithem for catching the pokemons as fast as we can with the limitation of 10 moves per sec.

**-MyPannel:** Screen the game and the entire course of the game.
* The yellow collor circles represents the pokemons.

* The red collor circles represents the agents and their id & value .

* The green color represents the value of pokemon.


**-Jlabel:**
* Game opening screen.
* The user will be request to enter his ID and the level at which he wants to play.

* After entering the right ID and level, the user will be request to press the start button and the game will begin.

### Methods
   **-matchPokemonsToAgents:** Build a HashMap for the agents, for each agent there is a pokemon
    and a list that represents the path of nodes from where the agent located to where his pokemon
    located by target the pokemons and send an agent to them by calculating the shortest distance
    from the pokemon to the agents. 
                      
   **-moveAgents:** Choses the next destination for each agent by using the HashMap that given 
    from the matchPokemonsToAgents method.  

   **-updatePoke:** Updates on which edge each Pokemon is located