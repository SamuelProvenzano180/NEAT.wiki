# GenomeData
**Inherits:** `Resource`

A container resource that stores the complete topology and weight data of a single neural network.

## Description
`GenomeData` is the serialized form of an evolved brain. It is produced by `NEATAgent.extract_pruned_network_data()` and is consumed by `NetworkAgent.load_genome()`. This is the file you save to disk to "save" your trained AI.

## Properties

| Type | Name | Description |
| :--- | :--- | :--- |
| `int` | **input_count** | Number of input neurons. |
| `int` | **output_count** | Number of output neurons. |
| `Array` | **neuron_genes** | List of neurons, including their type and leak values. |
| `Array` | **connection_genes** | List of connections, including source, target, weight, and status. |