Step 1: Under "Releases", select "NeuroEvolution of Augmenting Topologies (NEAT) for Godot 4.5+".

Step 2: Download the `.zip` file that matches the operating system you are running on (Linux, MacOS, or Windows).

Step 3: Make sure Godot is closed. In your Godot project folder (`res://`) on your computer, create a folder called `addons` (if it isn't already there). Within that `addons` folder, create another folder called `NEAT`.

Step 4: Unzip the folder you downloaded and drag the contents within into the newly created `NEAT` folder. You should specifically be dragging `bin`, `NEAT.gd`, `NEAT.gdextension`, and `plugin.cfg` directly into `addons/NEAT/`.

Step 5: Open your Godot project editor. (MacOS users: You may need to open your Mac's System Settings -> Privacy & Security to allow the plugin to run). Navigate to Project -> Project Settings -> Plugins and click the check box beside NEAT to enable the plugin.

Step 6: Restart the engine. If everything worked, you should see `"NEAT GDExtension plugin loaded"` in your output panel.

NOTE: This has been tested for MacOS and windows (briefly), but not for Linux currently.