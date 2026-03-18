# NEATAgent
**Inherits:** `RefCounted`

The core controller for the CTRNN-NEAT evolutionary process. This class manages the lifecycle of a population, from initial seeding to cross-generational breeding and optimization.

## Description
The `NEATAgent` implements the NEAT (Neuroevolution of Augmenting Topologies) algorithm with a focus on **Continuous-Time Recurrent Neural Networks (CTRNN)**.

## Methods

| Return Type | Method | Description |
| :--- | :--- | :--- |
| `void` | **[initialize_population](#initialize_population)** ( configuration: `NEATConfig` ) | Seeds a new population based on parameters in the provided config. |
| `void` | **[import_template](#import_template)** ( genome: `GenomeData`, config: `NEATConfig` ) | Resumes evolution using a specific genome as the starting template. |
| `PackedFloat32Array` | **[get_network_guess](#get_network_guess)** ( index: `int`, inputs: `PackedFloat32Array` ) | Passes inputs to a network and returns its current output state. |
| `void` | **[clear_network_memory](#clear_network_memory)** ( index: `int` ) | Resets the internal state of a specific network. |
| `void` | **[set_network_fitness](#set_network_fitness)** ( index: `int`, fitness: `float` ) | Assigns a performance score to a network for the current generation. |
| `float` | **[get_network_fitness](#get_network_fitness)** ( index: `int` ) | Retrieves the assigned fitness score for a specific network. |
| `int` | **[get_network_connection_amount](#get_network_connection_amount)** ( index: `int` ) | Returns the total count of enabled connection genes in a network. |
| `int` | **[get_network_neuron_amount](#get_network_neuron_amount)** ( index: `int` ) | Returns the total count of neurons in a network's topology. |
| `GenomeData` | **[extract_pruned_network_data](#extract_pruned_network_data)** ( index: `int` ) | Optimizes a network by removing dead-end paths and returns a new `GenomeData` resource. |
| `void` | **[next_generation](#next_generation)** ( ) | Performs the evolutionary step: Speciation, Culling, Breeding, and Mutation. |

---

## Method Descriptions

### initialize_population
```gdscript
func initialize_population(configuration: NEATConfig) -> void
```

Sets up a fresh population. It creates an initial set of networks with the specified input/output count, connecting them with random weights based on the initial_enabled_percent in the config.

NOTE: Bias node is automatically added as another input neuron. You must NOT add a 1.0 for bias input at the end of your guess array since that is dealt with internally.

### import_template
```gdscript
func import_template(genome_data: GenomeData, configuration: NEATConfig) -> void
```

Seeds the entire population using a single GenomeData object (usually a "Champion" from a previous run). This allows for continuous training or fine-tuning of an existing brain.

Note: In regard to `connection_cap` and `neuron_cap`, if the network created from `GenomeData` exceeds these values initially, no data will be immediately culled. Instead, mutations that cause the creation of enabled connections and neurons will not occur until the connection amount and neuron amount are less than those cap values.

### get_network_guess
```gdscript
func get_network_guess(index: int, inputs: PackedFloat32Array) -> PackedFloat32Array
```

Processes the input array through the network at the given index.

NOTE: Since CTRNN are being utilized, you may get different outputs from the same inputs since neurons are using leaky integrators.

NOTE: All activation functions and output functions are tanh. This means that neurons will only output values between -1.0 and 1.0.

### clear_network_memory
```gdscript
func clear_network_memory(index: int) -> void
```

Resets all internal neuron values. This is critical to call between separate evaluation trials to ensure an agent’s performance isn't being influenced by "memory" from a previous run.

### set_network_fitness
```gdscript
func set_network_fitness(index: int, fitness: float) -> void
```

Assigns a fitness score to a specific network. NEAT uses this to determine which networks survive and reproduce. Relatively, higher scores increase the probability of a network's genes being passed to the next generation. Fitness must be greater than 0 before `next_generation()` is called.

### get_network_fitness
```gdscript
func get_network_fitness(index: int) -> float
```

Returns the current fitness score assigned to the network at the specified index.

### get_network_connection_amount
```gdscript
func get_network_connection_amount(index: int) -> int
```

Returns the number of enabled connections in the specified network. Useful for applying evolutionary pressure against overly complex networks.

### get_network_neuron_amount
```gdscript
func get_network_neuron_amount(index: int) -> int
```

Returns the total number of neurons in the specified network. Useful for applying evolutionary pressure against overly complex networks.

### extract_pruned_network_data
```gdscript
func extract_pruned_network_data(index: int) -> GenomeData
```

Optimizes a network by identifying and removing dead-end neurons and connections that do not lead from an input to an output. Returns the result as a new `GenomeData` object.

### next_generation
```gdscript
func next_generation() -> void
```

Triggers the evolutionary step. This performs speciation, culls the weakest performers, breeds survivors, and applies mutations to the next generation of agents.