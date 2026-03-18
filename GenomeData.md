# GenomeData
**Inherits:** `Resource`

A container resource that stores the complete topology and weight data of a single neural network.

## Description
`GenomeData` is the completely efficient form of an evolved brain. It is produced by `NEATAgent.extract_pruned_network_data()`.

## Methods
| Return Type | Method | Description |
| :--- | :--- | :--- |
| `void` | **[initialize](#initialize)** ( genome_array: `Array` ) | Imports the genome_array array into the object. |
| `Array` | **[get_genome_contents](#initiget_genome_contentslize)** ( ) | Imports the genome_array array into the object. |

## Method Descriptions

### initialize
```gdscript
func initialize(inputs: int, outputs: int, population_size: int, desired_species_count: int, initial_enabled_percent: float, max_memory_frames: int, weight_mutation_chance: float, connection_mutation_chance: float, toggle_mutation_chance: float, neuron_mutation_chance: float, leak_mutation_chance: float, connection_cap: int, neuron_cap: int) -> void
```

Passes parameters into object.