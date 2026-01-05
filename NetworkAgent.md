# NetworkAgent
**Inherits:** `RefCounted`

A lightweight runtime class for executing a trained neural network.

## Description
While `NEATAgent` is for *training*, `NetworkAgent` is for *inference* (playing the game). It takes the data array exported by the trainer and reconstructs the network for fast execution. It does not possess any evolutionary capabilities.

## Methods

| Return Type | Method | Description |
| :--- | :--- | :--- |
| `void` | **[initialize_agent](#initialize_agent)** ( network_data ) | Loads a neural network from a data array. |
| `PackedFloat32Array` | **[guess](#guess)** ( inputs ) | Feeds input data into the network and returns the decision. |

## Method Descriptions

### initialize_agent
```gdscript
func initialize_agent(network_data: Array)