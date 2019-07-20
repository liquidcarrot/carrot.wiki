[Click here for a working example!](http://liquidcarrot.io/example.snake.AI/)

We're going to build a bot that can play Snake!

The following guide explains the key components of the AI code that's running the provided snake example.

The Liquid Carrot methods that are used are all imported at the start of the main javascript file:

```
const {Neat, Network, architect, methods} = carrot;
```

We could also have used them by simply calling `carrot.Neat(...)`, for example.

And carrot is imported by adding the following line to your HTML. Make sure that this is executed before any code that uses carrot, of course (e.g. place it at the top of your imports in the header)

```
<script src="https://liquidcarrot.io/carrot/cdn/0.3.0/carrot.js"></script>
```

In Liquid Carrot, bots run using a method called Neuroevolution, in particular an algorithm abbreviated Neat (NeuroEvolution of Augmented Topologies). So we start building our bot by initializing a Neat object.

```
const neat = new Neat(6,2,
  {
    population_size: GAMES,
  }
 )
```

The first two parameters indicate the number of inputs and outputs. So `new Neat(6,2)` indicates that the network we will be evolving has six inputs and two outputs. The third parameter is an options object and it is completely optional. If you open [the working example](http://liquidcarrot.io/example.snake.AI/) (http://liquidcarrot.io/example.snake.AI/), you will notice that there are many games running simultaneously. So we provide the option `population_size: GAMES`, where `GAMES` is the number of games.

This `neat` object will be passed around the app because we will use it to access our training bots.

```
const runner = new Runner({
  neat, // ←---- here we pass neat
  games: GAMES,
  gameSize: GAME_SIZE,
  gameUnit:  GAME_UNIT,
  frameRate: FRAME_RATE,
  maxTurns: MAX_TURNS,
  lowestScoreAllowed: LOWEST_SCORE_ALLOWED,
  score: { // the points the bot will receive for performing each action
    movedTowardsFood: POINTS_MOVED_TOWARDS_FOOD,
    movedAgainstFood: POINTS_MOVED_AGAINST_FOOD,
    ateFood: POINTS_ATE_FOOD
  },
  …, // more irrelevant stuff
  }
})

```

Remember that we passed the `Neat` object to the `Runner`? Now, inside the runner, we tell each game that the snake will be controlled by one of the brains in the current generation of Neat:

```
  startGeneration () {
     this.gamesFinished = 0

    for (let i = 0; i < this.games.length; i++) {
      // ------------- here note how we assign the brain
      this.games[i].snake.brain = this.neat.population[i];
      this.games[i].snake.brain.score = 0;
      // ------------- we also set the initial score to 0
      this.games[i].start();
    }
  }
```

In Neat, learning is done by generations. In each generation, many attempts at improved "brains" (neural networks) are created. Throughout the execution of the game/simulation, the new brains are tried out. The new brains are ranked according to their score, and then higher ranks are weighted more heavily by Neat when sorting out good brain structures vs bad brain structures.

In Liquid Carrot's Neat, the brains of each generation are stored in the array `neat.population`. This array will have a length determined by the parameter passed a while ago to Neat, `{ population_size: GAMES, }`.

Finally, in each game instance we provide the input to the brain, ask for an action to take, and provide it a score. This is done at every game step (i.e. snake tile movement).

In our case, the six inputs that we decided to give to each brain are: 
1. Can the snake move forward? (1/0)
2. Can the snake move left?
3. Can the snake move right?
4. Is the food forward?
5. Is the food to the left?
6. Is the food to the right?

Note that we could have given it many more inputs; for example, the entire playing field (a 32x32-long array I believe).

```
    const input = [canMoveForward, canMoveLeft, canMoveRight, isFoodForward, isFoodLeft, isFoodRight]
    const brain_output = this.brain.activate(input);
```

Now we ask for its output. Since we want true/false values, we will round the output.

```
    const output = brain_output.map(o => Math.round(o));

    // choose the highest number
    if (output[0] > 0 && output[1] > 0) {
      output[0] = brain_output[0] > brain_output[1];
      output[1] = brain_output[1] > brain_output[0];
    }
```

The idea is that the first value is higher than the second, the snake turns left. If the second is higher, the snake turns right. _Unless_ both are low (so 0) - in that case the snake keeps going forward.

To set the scores, we have the following lines in different sections of the code:

```
// turn left
this.brain.score += isFoodLeft ? this.scoreModifiers.movedTowardsFood : this.scoreModifiers.movedAgainstFood
```

```
// turn right
this.brain.score += isFoodRight ? this.scoreModifiers.movedTowardsFood : this.scoreModifiers.movedAgainstFood
```

```
// go forward
this.brain.score += isFoodForward ? this.scoreModifiers.movedTowardsFood : this.scoreModifiers.movedAgainstFood
```

```
// the snake ate the food
this.brain.score += this.scoreModifiers.ateFood
```


That's all folks!

![](https://media.giphy.com/media/mR3dXKpI6P8CA/giphy.gif)

- [With Love by Liquid Carrot](https://github.com/liquidcarrot/carrot)