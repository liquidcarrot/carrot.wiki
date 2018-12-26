# Neurons

__Useful Links__

* ["Simple" Description of Neural Networks](https://www.youtube.com/watch?v=aircAruvnKk&t=66s)
* [Neural Network Basics](http://www.uta.fi/sis/tie/neuro/index/Neurocomputing2.pdf)
* [The Role of Bias in Neural Networks](https://stackoverflow.com/questions/2480650/role-of-bias-in-neural-networks)

## Usage

### Getting Started

__Creating a Neuron__

```javascript
let Neuron = require('@liquid-carrot/carrot').Neuron

let n = new Neuron()
```

__Activating a Neuron__

```javascript
let Neuron = require('@liquid-carrot/carrot').Neuron

let n = new Neuron()

n.activate(Math.random(), function(error, results) {
  console.log(results) // 0.4254387327
})
```

__Teaching a Neuron__

```javascript
let Neuron = require('@liquid-carrot/carrot').Neuron

let n = new Neuron()

n.activate(Math.random(), function(error, conclusion) {
  console.log(results) // 0.4254387327
  n.propagate(0, function(error, fault) {
    console.log(results) // 0.124511366
  })
})
```

__Connecting two Neurons__

```javascript
let Neuron = require('@liquid-carrot/carrot').Neuron

let n0 = new Neuron()
let n1 = new Neuron()

n0.project(n1, function(error, connection) {
  console.log(connection)
})
```


### Reference

**`new Neuron()`**
* `new Neuron()`: Creates a new neuron.
* `new Neuron({ inputs: [n0, n1], outputs: [n2] })`: Creates a new neuron with `n0` and `n1` as incoming connections, and `n2` as an outgoing connection.
* `new Neuron(n0)`: Creates a new neuron with the same connections as `n0`

**`.is.input([callback])`**
* `neuron.is.input()`: Returns `true` if `neuron` has no incoming connections; Invokes _callback(error, isInput)_

**`.is.output([callback])`**
* `neuron.is.output()`: Returns `true` if `neuron` has no outgoing connections; Invokes _callback(error, isOutput)_

**`.project(object[, callback])`**
* `neuron.project(other_neuron)`: Connects `neuron` to `other_neuron`; Invokes _callback(error, connections)_
* `neuron.project(layer)`: Connects `neuron` to every neuron in `layer`; Invokes _callback(error, connections)_
* `neuron.project(group)`: Connects `neuron` to every neuron in `group`; Invokes _callback(error, connections)_

**`.activate(inputs[,callback])`**
* `.activate([0, 1, 0, 1])`: Activates `neuron` with the given `inputs`; _`inputs.length` must equal `connections.length`_; Invokes _callback(error, results)_

**`.propagate(feedback[,callback])`**
* `.propagate([1, 0, 1, 0])`: Calculates incoming connection errors; Invokes _callback(error, results)_

## Appendix

### Instance Functions

| Key | Description |
| --- | --- |
| `Neuron.prototype.is.input()` | Tests whether neuron has no input connections |
| `Neuron.prototype.is.output()` | Tests whether neuron has no output connections |
| `Neuron.prototype.project()` | Connects to another `neuron`, `layer`, or `group` |
| `Neuron.prototype.activate()` | Activates neuron and forward propagates results |
| `Neuron.prototype.learn()` | Calculates error, updates weights, and backward propagates error |

### Class Constants

| Key | Description |
| --- | --- |
| `Neuron.activations` | An object of typical activation/squash functions |
| `Neuron.activations.SIGMOID` |  `sigmoid` Squash Function |
| `Neuron.activations.RELU` |  `ReLU` Squash Function |
| `Neuron.activations.TANH` |  `tanh` Squash Function |
| `Neuron.activations.LINEAR` |  `identity` Squash Function |

### Properties

<table>
<thead>
  <tr>
    <th>Key</th>
    <th>Type</th>
    <th>Default</th>
    <th>Description</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td><code>connections</code></td>
    <td><code>Object</code></td>
    <td><code>[]</code></td>
    <td>All neuron connections</td>
  </tr>
  <tr>
    <td><code>connections.incoming</code></td>
    <td><code>[Connection]</code></td>
    <td><code>[]</code></td>
    <td>All incoming neuron connections</td>
  </tr>
  <tr>
    <td><code>connections.outgoing</code></td>
    <td><code>[Connection]</code></td>
    <td><code>[]</code></td>
    <td>All outgoing neuron connections</td>
  </tr>
  <tr>
    <td><code>bias</code></td>
    <td><code>Number</code></td>
    <td><a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/random"><b><code>Math.random()</code></b></a></td>
    <td>Check Out:
      <ul>
        <li><a href="https://stackoverflow.com/questions/2480650/role-of-bias-in-neural-networks">The Role of Bias in Neural Networks</a></li>
      </ul>
    </td>
  </tr>
  <tr>
    <td><code>rate</code></td>
    <td><code>Number</code></td>
    <td><code>0.3</code></td>
    <td>Check Out:
      <ul>
        <li><a href="https://www.quora.com/What-is-the-learning-rate-in-neural-networks">What is a "Learning Rate" in a Neural Network?</a></li>
        <li><a href="https://towardsdatascience.com/understanding-learning-rates-and-how-it-improves-performance-in-deep-learning-d0d4059c1c10">Learning Rates and Deep Learning Performance</a></li>
      </ul>
    </td>
  </tr>
  <tr>
    <td><code>activation</code></td>
    <td><code>"relu"</code>|<code>"sigmoid"</code>|<code>"tanh"</code>|<code>"linear"</code>|<code>Function</code></td>
    <td><code>"sigmoid"</code></td>
    <td>Check Out:
      <ul>
        <li><a href="https://www.analyticsvidhya.com/blog/2017/10/fundamentals-deep-learning-activation-functions-when-to-use-them/">Fundamentals of Deep Learning: Activation Functions</a></li>
        <li><a href="https://medium.com/the-theory-of-everything/understanding-activation-functions-in-neural-networks-9491262884e0">Understanding Activation Functions in Neural Networks</a></li>
        <li><a href="https://towardsdatascience.com/activation-functions-neural-networks-1cbd9f8d91d6">Activation Functions: Neural Networks</a></li>
      </ul>
    </td>
  </tr>
</tbody>
</table>