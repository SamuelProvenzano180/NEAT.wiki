# NEATConfig
**Inherits:** `Resource`

A configuration resource that stores the hyperparameters for the evolutionary process.

## Description
`NEATConfig` allows you to define how your population evolves. By saving this as a `.tres` file in Godot, you can easily tweak mutation rates or population sizes without recompiling your C++ code.

## Methods

| Return Type | Method | Description |
| :--- | :--- | :--- |
| `void` | **[initialize_population](#initialize_population)** ( configuration: `NEATConfig` ) | Seeds a new population based on parameters in the provided config. |

## Method Descriptions

### get_network_guess
```gdscript
func initialize(inputs: int, outputs: int, population_size: int, desired_species_count: int, initial_enabled_percent: float, max_memory_frames: int, weight_mutation_chance: float, connection_mutation_chance: float, toggle_mutation_chance: float, neuron_mutation_chance: float, leak_mutation_chance: float, connection_cap: int, neuron_cap: int) -> void
```

Processes the input array through the network at the given index.
NOTE: Si