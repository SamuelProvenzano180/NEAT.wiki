# NEATConfig
**Inherits:** `Resource`

A configuration resource that stores the hyperparameters for the evolutionary process.

## Description
`NEATConfig` allows you to define how your population evolves. By saving this as a `.tres` file in Godot, you can easily tweak mutation rates or population sizes without recompiling your C++ code.

## Properties

| Type | Name | Description |
| :--- | :--- | :--- |
| `int` | **population_size** | Number of agents per generation. |
| `int` | **desired_species_count** | The target number of species for the compatibility threshold logic. |
| `float` | **mutation_rate_weight** | Probability of a connection weight being mutated. |
| `float` | **mutation_rate_connection** | Probability of a new connection being added. |
| `float` | **mutation_rate_neuron** | Probability of a new neuron being added. |
| `float` | **mutation_rate_leak** | Probability of a neuron's leak value (time constant) being mutated. |
| `float` | **initial_enabled_percent** | Percentage of possible connections enabled during population initialization. |