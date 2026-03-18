# GenomeData
**Inherits:** `Resource`

A container resource that stores the complete topology and weight data of a single neural network.

## Description
`GenomeData` is the completely efficient form of an evolved brain. It is produced by `NEATAgent.extract_pruned_network_data()`.

## Methods
| Return Type | Method | Description |
| :--- | :--- | :--- |
| `void` | **[initialize](#initialize)** ( genome_array: Array ) | Imports the genome array into the object. |
| `Array` | **[get_genome_contents](#initiget_genome_contentslize)** ( ) | Getter for the genome array. |
| `void` | **[print](#print)** ( ) | Print out the genome contents. |

## Method Descriptions

### initialize
```gdscript
func initialize(genome_array: `Array`) -> void
```

Imports the genome array into the object.

### get_genome_contents
```gdscript
func get_genome_contents() -> Array
```

Getter for the genome array.

### print
```gdscript
func print() -> void
```

Prints the neuron data (id, leak value) and connection data (id, from connection, to connection, weight value).