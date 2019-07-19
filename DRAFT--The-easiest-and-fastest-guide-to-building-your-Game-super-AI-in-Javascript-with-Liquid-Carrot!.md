# SUPER WORK IN PROGRESS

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

We want the bot to be working well by the time the player plays against it (or whenever the user has to do anything with the bot). So we want to train the bot beforehand. To do that, we make a simulation in which the bot will learn how it should behave. We are going to use the function

```
bot.deploySimulation(startSimulation, endSimulation);
```

This function requires telling the bot what function starts the simulation, and what function ends it. Also, the function `startSimulation` receives a function that will be called if the simulation finishes.

```
// the simulation requires that both the player bot and the enemy bot are playing
let number_of_bots_ready = 0;
function startSimulation(simulationOverCallback) {
  number_of_bots_ready++;
  if (number_of_bots_ready < 2) return;
  


bot_simulation_interface = 
```

Then you need to tell the bot how does the environment look like



