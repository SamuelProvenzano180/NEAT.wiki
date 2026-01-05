# NEATAgent
**Inherits:** `RefCounted`

The core manager node for the evolutionary algorithm. Use this to train your population.

## Description
The `NEATAgent` handles the complex logic of managing a population of neural networks. It automatically handles speciation, fitness tracking, mutation, and breeding. 

## Methods

| Return Type | Method | Description |
| :--- | :--- | :--- |
| `void` | **[initialize_population](#initialize_population)** ( inputs, outputs, population_size=150, ... ) | Initializes the first generation with random weights. |
| `void` | **[import_template](#import_template)** ( network_data, population_size=150, ... ) | Initializes a population based on an existing trained network. |
| `void` | **[next_generation](#next_generation)** ( ) | Triggers the evolutionary step: culls weak networks and breeds new ones. |
| `void` | **[set_mutation_rates](#set_mutation_rates)** ( weight, connection, enable, node ) | Configures the probabilities for different mutation types. |
| `PackedFloat32Array` | **[get_network_guess](#get_network_guess)** ( index, inputs ) | Runs the specific network at `index` and returns the output. |
| `PackedFloat32Array` | **[get_champion_guess](#get_champion_guess)** ( inputs ) | Runs the best performing network from the *previous* generation. |
| `void` | **[set_network_fitness](#set_network_fitness)** ( index, fitness ) | Assigns a fitness score to a specific network. |
| `float` | **[get_champion_fitness](#get_champion_fitness)** ( ) | Returns the highest fitness score achieved in the current generation. |
| `int` | **[get_champion_connection_count](#get_champion_connection_count)** ( ) | Returns the complexity (connection count) of the champion. |
| `Array` | **[extract_champion_data](#extract_champion_data)** ( ) | Exports the data of the global champion for saving or use in `NetworkAgent`. |
| `void` | **[set_stagnation_limit](#set_stagnation_limit)** ( limit ) | Sets how many generations without improvement allowed before a full reset. |
| `void` | **[set_connection_size_limit](#set_connection_size_limit)** ( limit ) | Caps the maximum number of connections a network can grow to. |
| `void` | **[force_champion_reset](#force_champion_reset)** ( ) | Clears the current champion cache. |

## Method Descriptions

### initialize_population
```gdscript
func initialize_population(inputs: int, outputs: int, population_size: int = 150, hidden_activation: String = "tanh", output_activation: String = "tanh", species_count: int = 8)
```

Initializes a fresh population.  
For inputs, a bias node is automatically added internally.  
activations: Must be "tanh", "sigmoid", "relu", or "linear".  

### import_template
```gdscript
func import_template(network_data: Array, population_size: int = 150, species_count: int = 8)
```

Seeds the population using a pre-trained network (from extract_champion_data). Use this to resume training / fine-tune an existing AI.

### set_mutation_rates
```gdscript
func set_mutation_rates(rate_weight_mutate: float = 0.8, rate_connection_mutate: float = 0.1, rate_enable_mutate: float = 0.05, rate_node_mutate: float = 0.03)
```

Sets the probabilities (0.0 to 1.0) for mutations during breeding.

### next_generation
```gdscript
func next_generation()
```

Calculates fitness for all species, removes the lowest performing networks, breeds the survivors, and applies mutations. Call this after every agent has finished their run and has been assigned a fitness value.

### get_network_guess
```gdscript
func get_network_guess(index: int, inputs: PackedFloat32Array) -> PackedFloat32Array
```

Feeds the inputs into the network at the specific index within the population. Returns the output decisions.

### extract_champion_data
```gdscript
func extract_champion_data() -> Array
```

Returns a serialized Array containing the Global Champion's structure.  
Returns: An Array containing [inputs, outputs, hidden_func, output_func, connection_arrays...].  
Usage: Save this array to a JSON file to save your AI, or pass it to NetworkAgent to run it.  
