# NEAT Plugin for Godot

This plugin provides a C++ implementation of Neuroevolution of Augmenting Topologies (NEAT) for Godot 4.5+. It evolves Continuous-Time Recurrent Neural Networks, allowing your AI agents to possess temporal dynamics and short term memory.

## What is included?
There are 4 classes used in this plugin:

1. **[NEATAgent](NEATAgent)**
   * Use this class during the training phase.
   * It manages the population, handles mutations, tracks fitness, and performs speciation.
   * It is computationally heavy because it manages hundreds of networks in a short period of time.

2. **[NetworkAgent](NetworkAgent)**
   * This class runs a single network.
   * It is lightweight and is used for your final game.
   * You use `NEATAgent` to export data, and `NetworkAgent` to import and run it.

3. **[NEATConfig](NEATConfig)**
   * Use this class to define settings for your training process.
   * It is a holder for the parameters of the training process.

4. **[GenomeData](GenomeData)**
   * Use this class to contain a network's data.
   * Stores the specific topology (weights, connections neurons, leaks, etc) for the network.

## How to import the plugin into your godot project
Step 1: Under "Releases", select "NeuroEvolution of Augmenting Topologies (NEAT) for Godot 4.5+".
Step 2: Download the '.zip' file that matches the operating system you are running on (Linux, MacOS, or Windows).
Step 3: Make sure Godot is closed. In your Godot project folder ('res://') on your computer, create a folder called 'addons' (if it isn't already there). Within that 'addons' folder, create another folder called 'NEAT'.
Step 4: Unzip the folder you downloaded and drag the contents within into the newly created 'NEAT' folder. You should specifically be dragging 'bin', 'NEAT.gd', 'NEAT.gdextension', and 'plugin.cfg' directly into 'addons/NEAT/'.
Step 5: Open your Godot project editor. (MacOS users: You may need to open your Mac's System Settings -> Privacy & Security to allow the plugin to run). Navigate to Project -> Project Settings -> Plugins and click the check box beside NEAT to enable the plugin.
Project Settings -> Plugins and click the check box beside NEAT to enable the plugin.
Step 6: Restart the engine. If everything worked, you should see '"NEAT GDExtension plugin loaded"' in your Output panel.