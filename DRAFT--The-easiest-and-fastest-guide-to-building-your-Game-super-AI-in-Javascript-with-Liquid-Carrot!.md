# SUPER WORK IN PROGRESS
# The final bot code
For those that like looking at an example and just learning from it, here is the full code for the bot part:

<insert final code for the bot (not the simulation)>

# The guide
First, make sure you have access to Carrot's API. If you're running your bot in a website, just include this link in the <head> section.
```
<script src="https://liquidcarrot.io/carrot/cdn/0.2.27/carrot.js"></script>
```

In this example, we are going to make the bot play a very simple game: avoiding the mouse. There are two rules in this game:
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
enemy_input_example = [0.7, 0.2];
enemy_output_example = [-2, 2]
enemy_example = { input: enemy_input_example, output: enemy_output_example };

player_input_example = [-0.5, 0.6];
player_output_example = [-4, 3];
player_example = { input: player_input_example, output: player_output_example };

enemy_bot.addExample(enemy_example);
player_bot.addExample(player_example);
```


We want the bot to be working well by the time the player plays against it (or whenever the user has to do anything with the bot). So we want to train the bot beforehand. To do that, we make a simulation in which the bot will learn how it should behave. We are going to use the function

```
bot.deploySimulation(startSimulation, endSimulation);
```

This function requires telling the bot what function starts the simulation, and what function ends it. Also, the function `startSimulation` receives a function that will be called if the simulation finishes.

This is the simulation function. There are many comments explaining the code. Further explanation is provided afterward.
```
// the simulation requires that both the player bot and the enemy bot are playing
let number_of_bots_ready = 0;
function startSimulation(simulationOverCallback) {
  number_of_bots_ready++;
  if (number_of_bots_ready < 2) return;
  
  const update = function () {
    player_position = getPlayerPosition();
    enemy_position = getBallPosition();
    if (distance(player_position, enemy_position) < 0.04) {
      player_bot.

  }
}
```
  
```
bot_simulation_interface = 
```

Then you need to tell the bot how does the environment look like



