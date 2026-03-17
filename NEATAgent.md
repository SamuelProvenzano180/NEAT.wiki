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
| `GenomeData` | **[extract_pruned_network_data](#extract_pruned_network_data)** ( index: `int` ) | Optimizes a network by removing "dead-end" paths and returns a new `GenomeData` resource. |
| `void` | **[next_generation](#next_generation)** ( ) | Performs the evolutionary step: Speciation, Culling, Breeding, and Mutation. |

---

## Method Descriptions

### initialize_population
```gdscript
func initialize_population(configuration: NEATConfig) -> void
```

Sets up a fresh population. It creates an initial set of networks with the specified input/output count, connecting them with random weights based on the initial_enabled_percent in the config.

### initialize_population
```gdscript
func initialize_population(configuration: NEATConfig) -> void
```