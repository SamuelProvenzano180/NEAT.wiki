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
| `void` | **[set_mutation_rates](#set_mutation_rates)** ( weight, connection, enable, node ) | Configures the probabilities for different mutation types. |
| `void` | **[next_generation](#next_generation)** ( ) | Triggers the evolutionary step: culls weak networks and breeds new ones. |
| `PackedFloat32Array` | **[get_network_guess](#get_network_guess)** ( index, inputs ) | Runs the specific network at `index` and returns the output. |
| `PackedFloat32Array` | **[get_champion_guess](#get_champion_guess)** ( inputs ) | Runs the best performing network from the *previous* generation. |
| `void` | **[set_network_fitness](#set_network_fitness)** ( index, fitness ) | Assigns a fitness score to a specific network. |
| `float` | **[get_champion_fitness](#get_champion_fitness)** ( ) | Returns the highest fitness score achieved in the current generation. |
| `int` | **[get_champion_connection_count](#get_champion_connection_count)** ( ) | Returns the complexity (connection count) of the champion. |
| `void` | **[set_stagnation_size_limit](#set_stagnation_size_limit)** ( limit ) | Sets how many generations without improvement allowed before a full reset. |
| `void` | **[set_connection_size_limit](#set_connection_size_limit)** ( limit ) | Caps the maximum number of connections a network can grow to. |
| `void` | **[force_champion_reset](#force_champion_reset)** ( ) | Erases the current champion. |
| `bool` | **[has_champion](#has_champion)** ( ) | Checks if a champion exists. |
| `Array` | **[extract_champion_data](#extract_champion_data)** ( ) | Exports the data of the global champion for saving or use in `NetworkAgent`. |

## Method Descriptions

### initialize_population
```gdscript
func initialize_population(inputs: int, outputs: int, population_size: int = 150, hidden_activation: String = "tanh", output_activation: String = "tanh", species_count: int = 8, initial_enabled_percent: float = 0.25)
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

### get_champion_guess
```gdscript
func get_champion_guess(inputs: PackedFloat32Array) -> PackedFloat32Array
```

Feeds the inputs into the champion network. Returns the output decisions.

### set_network_fitness
```gdscript
func set_network_fitness(index: int, fitness: float)
```

Assigns a fitness score to a specific network. You must call this for every agent before calling next_generation.  
index: The ID of the network (0 to population_size - 1).  
fitness: The score (higher means network performed better). Must be > 0.  

### get_champion_fitness
```gdscript
func get_champion_fitness() -> float
```

Returns the highest fitness score achieved in the current generation. Useful for displaying "High Score" UI to the player.

### get_champion_connection_count
```gdscript
func get_champion_connection_count() -> int
```

Returns the number of active connections in the champion network. Useful for tracking how complex/smart your AI is becoming.

### set_stagnation_limit
```gdscript
func set_stagnation_limit(limit: int)
```

Sets the "patience" of the evolution.  
limit: The number of generations allowed to pass without a new global high score.  
If this limit is reached, the system performs a "Mass Extinction" (resets everyone to the champion) to break out of a local optimum.  

### set_connection_size_limit
```gdscript
func set_connection_size_limit(limit: int)
```

Sets a hard cap on network complexity.
limit: Maximum number of connections allowed.  
If a network reaches this size, it will stop mutating new connections (but can still adjust weights). Useful for keeping performance high.  
If this limit is changed to a lower value and a networks connection count exceeds the new value, the network will not decrease its connection count. It will simply no longer perform mutations that can add an active connection.

### force_champion_reset
```gdscript
func force_champion_reset()
```

Manually deletes the stored champion and resets the high score to 0.  
Will also reset stagnation counter back to 0.  
Use this if a network gets a really high fitness out of luck without actually demonstrating skill in the environment.

### has_champion
```gdscript
func has_champion() -> bool
```

Check if a champion exists.

### extract_champion_data
```gdscript
func extract_champion_data() -> Array
```

Returns a serialized Array containing the Global Champion's structure (only contains useful active connections).  
Returns: An Array containing [inputs, outputs, hidden_func, output_func, connection_arrays...].  
Save this array to a JSON file to save your AI, or pass it to NetworkAgent to run it.  

