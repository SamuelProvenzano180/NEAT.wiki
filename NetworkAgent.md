# NetworkAgent
**Inherits:** `RefCounted`

A class designed to run a single trained CTRNN-NEAT network. Use this class for execution of the trained network in your game.

## Description
The `NetworkAgent` is optimized for execution speed and low memory usage. It does not contain any evolutionary logic (mutation, speciation, etc.). Instead, it loads a `GenomeData` object and processes inputs based on that specific topology.

## Methods

| Return Type | Method | Description |
| :--- | :--- | :--- |
| `void` | **[load_genome](#load_genome)** ( genome: `GenomeData` ) | Initializes the agent with a specific neural topology. |
| `PackedFloat32Array` | **[get_guess](#get_guess)** ( inputs: `PackedFloat32Array` ) | Processes inputs and returns the current network output. |
| `void` | **[clear_memory](#clear_memory)** ( ) | Resets all internal leaky integrator states to 0. |

---

## Method Descriptions

### initialize_agent
```gdscript
func initialize_agent(genome: GenomeData) -> void
```

Sets up the internal neural structure.

### guess
```gdscript
func guess(inputs: PackedFloat32Array) -> PackedFloat32Array
```

Processes the input array through the network.

NOTE: Since CTRNN are being utilized, you may get different outputs from the same inputs since neurons are using leaky integrators.

NOTE: All activation functions and output functions are tanh. This means that neurons will only output values between -1.0 and 1.0.

### clear_memory
```gdscript
func clear_memory() -> void
```

Resets all internal neuron values. This is critical to call between separate runs to ensure an agent’s performance isn't being influenced by "memory" from a previous run.