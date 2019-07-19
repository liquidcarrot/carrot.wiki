# SUPER WORK IN PROGRESS
# The final bot code
For those that like looking at an example and just learning from it, here is the full code for the bot (without comments):

<insert final code for the bot (not the simulation) without the comments, to emphasize length of code>

# The guide
First, make sure you have access to Carrot's API. If you're running your bot in a website, just include this link in the <head> section.
```
<script src="https://liquidcarrot.io/carrot/cdn/0.3.0/carrot.js"></script>
```

In this example, we are going to make the bot play a very simple game: avoiding the ball. There are two rules in this game:
1. The user cannot leave the playing area.
2. The user cannot touch the ball that is following the mouse.

Here is the game in action, with the trained bot.

<insert game here>

In this guide, we are going to assume that the game has been coded already. If you're interested in the code for the game, it is provided at the end of the guide.

# Building the bot

First, you need to get a bot object. In this case, to train the bot, we are going to create another bot that will behave like a user. The enemy bot will train by playing against the user bot.

```
enemy_bot = Carrot.newBot();
player_bot = Carrot.newBot();
```

The bots require at least one example input and output for each kind of input and output. We will make the enemy bot tell us in what direction to move itself, and the player bot in what direction to move itself. Each bot will receive the position of the other bot and the position of itself.

The position will be encoded like this: `[x_position, y_position]`. The position coordinates will be between -1 and 1, where 1 and -1 would be the borders of the screen. The direction will be encoded like this `[x_velocity, y_velocity]`. To make the movements realistic, the max velocity per direction will be capped at 5 for the player and 2 for the enemy.

```
enemy_input_example = { player_position: [0.7, 0.2], position: [-0.5, 0.6] };
enemy_output_example = { velocity: [-2, 2] };
enemy_example = { input: enemy_input_example, output: enemy_output_example };

player_input_example = { enemy_position: [-0.5, 0.6], position: [0.7, 0.2] };
player_output_example = { velocity: [-4, 3] };
player_example = { input: player_input_example, output: player_output_example };

enemy_bot.addExample(enemy_example);
player_bot.addExample(player_example);
```


We want the bot to be working well by the time the player plays against it (or whenever the user has to do anything with the bot). So we want to train the bot beforehand. To do that, we make a simulation in which the bot will learn how it should behave. We are going to use the function `bot.deploySimulation(startSimulation, endSimulation)` which returns a bot simulation interface. More on that soon.

This function requires telling the bot what function starts the simulation, and what function ends it. Also, the function `startSimulation` receives a function that will be called if the simulation finishes.

This is the simulation function. There are many comments explaining the code. Further explanation is provided afterward.
```
// the simulation requires that both the player bot and the enemy bot are playing
number_of_bots_ready = 0;
bot_simulation_over_callbacks = [];
function startSimulation(simulationOverCallback) {
  number_of_bots_ready++;
  if (number_of_bots_ready > 2) throw Error('More than two bots attempted to start the simulation - something is wrong');
  bot_simulation_over_callbacks.push(simulationOverCallback);
  if (number_of_bots_ready < 2) return;
  
  
  const update = function () {
    player_position = getPlayerPosition();
    enemy_position = getBallPosition();
    if (distance(player_position, enemy_position) < 0.04 || playerIsOutOfBounds(player_position)) {
      // the enemy caught the player
      player_bot_simulation_interface.stimulus(-10);
      enemy_bot_simulation_interface.stimulus(10);
      
      // tell the bots that the simulation has finished
      bot_simulation_over_callbacks.forEach(callback => {
        setTimeout(callback, 0);
      });
      return;
    }

    // We're also going to guide the enemy bot a bit by rewarding it for being close to the player
    distance_based_stimulus = 0.0001 / distance(player_position, enemy_position);
    enemy_bot_simulation_interface.stimulus(distance_based_stimulus);

    // we want the enemy bot to act fast, instead of being lazy and 
    // getting rewarded for being close to the player
    // so we will penalize based on time alive
    enemy_bot_simulation_interface.stimulus(-0.001);
    player_bot_simulation_interface.stimulus(0.001); // reward player for staying alive
    
    // now tell each bot the position of the other bot and their position
    player_bot_simulation_interface.updateState({ enemy_position, position: player_position });
    enemy_bot_simulation_interface.updateState({ player_position, position: enemy_position });

    // now request a decision
    
    
    // now move according to the decision

    // now call update again in the future
  }
}
```
  
```
bot_simulation_interface = 
```

Then you need to tell the bot how does the environment look like



