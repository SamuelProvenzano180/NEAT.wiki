# Welcome to the NEAT Plugin for Godot

This plugin provides a high-performance C++ implementation of Neuroevolution of Augmenting Topologies (NEAT) for Godot 4.5+.

## Workflow
There are two main classes used in this plugin:

1. **[NEATAgent](NEATAgent)** - The **Trainer**.
   * Use this class during the training phase.
   * It manages the population, handles mutations, tracks fitness, and performs speciation.
   * It is computationally heavier because it manages hundreds of networks in a short period of time.

2. **[NetworkAgent](NetworkAgent)** - The **Runner**.
   * Use this class for your finished game or for saving/loading trained agents.
   * It is lightweight and only runs a *single* network.
   * You use `NEATAgent` to export data, and `NetworkAgent` to import and run it.