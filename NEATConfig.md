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
func get_network_guess(index: int, inputs: PackedFloat32Array) -> PackedFloat32Array
```

Processes the input array through the network at the given index.
NOTE: Si