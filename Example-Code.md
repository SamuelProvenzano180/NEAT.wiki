NOTE: This demo project was created using Godot 4.5

In a Godot project after the plugin has been imported, create a new scene. Attach a script to that root node (Node2D) and paste the script below into it. Run the program and watch NEAT learn to play Lunar Lander.

`extends Node2D`

`var ship_img_data = "iVBORw0KGgoAAAANSUhEUgAAABsAAAAlCAYAAACzpJKIAAAAAXNSR0IArs4c6QAAAERlWElmTU0AKgAAAAgAAYdpAAQAAAABAAAAGgAAAAAAA6ABAAMAAAABAAEAAKACAAQAAAABAAAAG6ADAAQAAAABAAAAJQAAAADoHlIeAAABH0lEQVRIDe2W0Q7DIAhF57L//2WnztuiIsi0Jlu6F9Qhh4tK6h72nydbHBmrQ4tzgnh/spw7th8DiTjkFAIExgmpA2aoGkt10EAAjwA1mKgIIFgNKMFMoBHgE047rKhsIgE2LrsYIP2rN55BE3trGV+9RKV31duDdfLYsZTsVmVbYd0yFvrJhJbIWmqTMgqK/HpOcmKHJhgbwbB4w1Kx6gtRz7WKmm+jFUAT+N8zazpzlv37XZ9TtkIV7kURn04SZOa2gQBL2lniABYYKwUB97EZmj5pLwUBG4Fb35nYQUjNkaBqpePowlBnNXrlEPZ1j4Ut47egzA3bce/KTFhY6bJu1sAmVSEzVl0Dg/cVtoAtUoU8WXXxz9g+rmohR+w3SLQ/Wdq6sFYAAAAASUVORK5CYII="`
`var flame_img_data = "iVBORw0KGgoAAAANSUhEUgAAAA0AAAAyCAYAAACHx1EEAAAAAXNSR0IArs4c6QAAAERlWElmTU0AKgAAAAgAAYdpAAQAAAABAAAAGgAAAAAAA6ABAAMAAAABAAEAAKACAAQAAAABAAAADaADAAQAAAABAAAAMgAAAACKuzf5AAAA3UlEQVRIDe2U0RXDIAhFNRt0hczQ/SfIDF2hI9g+5R0J4rHJ6Sd+RBFuHhBjSjGiA9GB6EB0YNmBrCJKOcTa1e6rrfOzzjV+U+6fl4S6ygSVLArchHooU3tIrrR7hAMp52w5KiGSKpwNDWhZDxnWdVZy8q+A2T9DfOVi/gMkX38QMvtQynJEhli7waPkp/duBy1xNrQPmSBrjhDzpwptRRJa1sV6wBJS71kvb0H6z4VEP4f715J6dGoIuqU0h5yuQQXDpoe9niIC1IUCJ8ZcqfkvPaGGS6ReJFfIKfABsjMn0f7pHIsAAAAASUVORK5CYII="`

`#CREATE OBJECTS`
`#Create random number generator`
`var randNum = RandomNumberGenerator.new()`
`#Create all of the classes from NEAT library`
`var config = NEATConfig.new()`
`var neat = NEATAgent.new()`
`var best_ship_genome = GenomeData.new()`
`var test_ship = NetworkAgent.new()`

`#CONFIG VARIABLES`
`const INPUTS = 7`
`const OUTPUTS = 2`
`const POPULATION_SIZE = 150`
`const SPECIES_COUNT = 13 #Must be at least 5 and less than POPULATION_SIZE / 10`
`const INITIAL_CONNECTIONS = 0.75 #Given the initial input to output connections, how many start as enabled (1.0 = 100%)`
`const WEIGHT_MUTATE_RATE = 1.0`
`const CONNECTION_MUTATE_RATE = 0.04`
`const TOGGLE_MUTATE_RATE = 0.01`
`const NODE_MUTATE_RATE = 0.01`

`#ENVIRONMENT VARIABLES`
`const GRAVITY = 350.0`
`const ENGINE_ACCEL = 450.0`
`const TORQUE_ACCEL = 1.8`

`#MODE (Left button to change)`
`var mode = "train"`
`var current_mode`

`#OTHER`
`var gen = 0`
`var current_trial = 0`
`var time_left`
`var ship_starting_pos`
`var ships = []`
`var label_node`
`#Track best fitness (the ship thats genome will be stored in best_ship_genome)`
`var best_ship_fitness = 0.0`

`var engine_speed = 25.0 #Speed up the engine for faster training (1.0 = normal speed, 2.0 = double speed, ...). Be careful with this!`
`var max_time_per_trial = 12.0 #12 second to land`
`var trials_per_gen = 5 #This means each ship must land 5 times in order to get average landing score to prevent lucky spawn and lucky high reward`
`var force_champ_reset = 100 #generations that must pass before forcing a champ reset (another safeguard against lucky landing)`

`class ShipData:`
	`#Just storing this as a static variable so i dont need to pass it into functions to access it`
	`static var flag`
	`#The node of this ship`
	`var shipNode`
	
	`#Ship properties`
	`var pos = Vector2(0.0, -220.0)`
	`var rot = 0.0`
	`var vel = Vector2.ZERO`
	
	`var enabled = true`
	`var accumulated_fitness = 100.0 #Give initial bonus`
	
	`func _init(flag_, shipNode_) -> void:`
		`flag = flag_`
		`shipNode = shipNode_`
	
	`func reset(starting_pos):`
		`pos = Vector2(starting_pos, -220.0)`
		`rot = 0.0`
		`vel = Vector2.ZERO`
		`enabled = true`
		`accumulated_fitness = 100.0`
	
	`#Actual physics of the ship`
	`func update_ship(delta, throttle, turn):`
		
		`shipNode.get_child(0).get_child(0).scale = Vector2.ONE * pow(throttle, 2)`
		
		`#Apply gravity`
		`vel.y += GRAVITY * delta`
		
		`#Move ship depending on throttle and its up direction`
		`var thrust_dir = Vector2.UP.rotated(rot)`
		`vel += thrust_dir * (throttle * ENGINE_ACCEL * delta)`
		
		`#Rotate the ship`
		`rot += turn * TORQUE_ACCEL * delta`
		`#Move the ship`
		`pos += vel * delta`
		
		`shipNode.position = get_pos()`
		`shipNode.rotation = get_rot()`
	
	`#Get the state of the ship (inputs of the network)`
	`func get_state():`
		`var dist_to_flag = flag.global_position - pos`
		`var dist_to_wall = pos`
		`return PackedFloat32Array([`
			`clamp(dist_to_wall.x / 576.0, -1.0, 1.0),`
			`clamp(dist_to_wall.y / 324.0, -1.0, 1.0),`
			`clamp(dist_to_flag.x / 1152.0, -1.0, 1.0),`
			`clamp(dist_to_flag.y / 648.0, -1.0, 1.0),`
			`clamp(vel.x / 450.0, -1.0, 1.0),`
			`clamp(vel.y / 450.0, -1.0, 1.0),`
			`clamp(rad_to_deg(rot) / 90.0, -1.0, 1.0),`
		`])`
	
	`func apply_reward(score_delta):`
		`accumulated_fitness += score_delta`
	
	`func did_hit_wall():`
		`return pos.y < -304.0 or pos.x < -546.0 or pos.x > 546.0`
	
	`func did_hit_ground():`
		`return pos.y > 304.0`
	
	`func eliminate():`
		`enabled = false`
	
	`func get_fitness():`
		`if accumulated_fitness <= 0.01: return 0.01`
		`return accumulated_fitness`
	
	`func get_pos():`
		`return pos`
	
	`func get_vel():`
		`return vel`
	
	`func get_rot():`
		`return rot`
	
	`func is_enabled():`
		`return enabled`

`func initialize_window_properties():`
	`#Black background`
	`RenderingServer.set_default_clear_color(Color.BLACK)`
	
	`#Set resolution to (1152, 648)`
	`var window = get_window()`
	`var resolution = Vector2i(1152, 648)`
	`window.content_scale_size = resolution`
	`window.size = resolution`
	`window.move_to_center()`
	`window.content_scale_mode = Window.CONTENT_SCALE_MODE_CANVAS_ITEMS`
	`#Increase physics frames so nothing is skipped`
	`Engine.max_physics_steps_per_frame = int(engine_speed)`
	
	`get_viewport().canvas_item_default_texture_filter = Viewport.DEFAULT_CANVAS_ITEM_TEXTURE_FILTER_NEAREST`

`func initialize_neat():`
	`#Set up the neat configuration`
	`config.initialize(INPUTS, OUTPUTS, POPULATION_SIZE, SPECIES_COUNT, INITIAL_CONNECTIONS, WEIGHT_MUTATE_RATE, CONNECTION_MUTATE_RATE, TOGGLE_MUTATE_RATE, NODE_MUTATE_RATE)`
	
	`#Initialize the first population in NEAT given the configuration settings (use this if starting a training process)`
	`neat.initialize_population(config)`
	
	`#Import data, assign that data to a genome, then import that genome template and use config settings (use this if resuming a training process using genome data)`
	`#var import_data = [8, 2, [1, 8, 0.32637512683868], [1, 10, 0.65536147356033], [2, 9, 1.04183828830719], [3, 8, -0.53369921445847], [3, 14, 0.43400871753693], [3, 16, 0.4502070248127], [4, 9, -0.92497211694717], [4, 12, -0.43492788076401], [4, 14, 0.54411935806274], [4, 16, -0.28102505207062], [5, 8, 2.66900682449341], [5, 10, -0.61479961872101], [6, 9, -1.95864701271057], [6, 11, -0.97643214464188], [7, 8, 0.19391617178917], [7, 13, -0.8073439002037], [7, 14, -1.26484084129333], [7, 16, -0.51458162069321], [10, 16, -0.19211566448212], [11, 14, -0.12684881687164], [11, 16, 0.31627705693245], [12, 9, 0.29102486371994], [12, 15, 1.08921349048615], [13, 8, -0.28785419464111], [13, 14, 0.55298346281052], [14, 16, -0.50482183694839], [15, 8, -0.35370123386383], [16, 8, 0.79390281438828]]`
	`#var import_genome = GenomeData.new()`
	`#import_genome.initialize(import_data)`
	`#neat.import_template(import_genome, config)`

`func img_data_to_texture(img_data):`
	`var buffer = Marshalls.base64_to_raw(img_data)`
	`var img = Image.new()`
	`img.load_png_from_buffer(buffer)`
	`return ImageTexture.create_from_image(img)`

`func create_environment():`
	
	`#Create camera`
	`var camera = Camera2D.new()`
	`add_child(camera)`
	`camera.enabled = true`
	
	`#Create background stars`
	`var stars = GPUParticles2D.new()`
	`stars.amount = 400`
	`stars.lifetime = 10.0`
	`var particles = ParticleProcessMaterial.new()`
	`particles.emission_shape = ParticleProcessMaterial.EMISSION_SHAPE_BOX`
	`particles.emission_box_extents = Vector3(572.0, 324.0, 1.0)`
	`particles.gravity = Vector3.ZERO`
	`var scale_curve = CurveTexture.new()`
	`var curve = Curve.new()`
	`curve.add_point(Vector2(0.0, 0.0))`
	`curve.add_point(Vector2(0.5, 1.0))`
	`curve.add_point(Vector2(1.0, 0.0))`
	`scale_curve.curve = curve`
	`particles.scale_curve = scale_curve`
	`stars.process_material = particles`
	`add_child(stars)`
	
	`#Create flag`
	`var flag_node = Node2D.new()`
	`var flag_fly = Polygon2D.new()`
	`flag_fly.polygon = PackedVector2Array([Vector2(-8.0, -64.0), Vector2(8.0, -64.0), Vector2(32.0, -52.0), Vector2(8.0, -40.0), Vector2(-8.0, -40.0)])`
	`flag_fly.color = Color.RED`
	`var flag_pole = Polygon2D.new()`
	`flag_pole.polygon = PackedVector2Array([Vector2(-8.0, 0.0), Vector2(-8.0, -40.0), Vector2(8.0, -40.0), Vector2(8.0, 0.0)])`
	`flag_pole.color = Color.WHITE`
	`add_child(flag_node)`
	`flag_node.add_child(flag_fly)`
	`flag_node.add_child(flag_pole)`
	`flag_node.position.y = 324.0`
	
	`#Add a node to hold the ships in`
	`var ship_manager_node = Node2D.new()`
	`add_child(ship_manager_node)`
	
	`#Cycle through amount of ships we want to create`
	`for i in POPULATION_SIZE:`
		`#Create the ships node / visual`
		`var ship_node = Node2D.new()`
		`ship_manager_node.add_child(ship_node)`
		`var ship_texture = Sprite2D.new()`
		`ship_texture.texture = img_data_to_texture(ship_img_data)`
		`var flame_texture = Sprite2D.new()`
		`flame_texture.texture = img_data_to_texture(flame_img_data)`
		`ship_node.add_child(ship_texture)`
		`var random_color = Vector3(randf_range(0.1, 1.0), randf_range(0.1, 1.0), randf_range(0.1, 1.0)).normalized()`
		`ship_texture.self_modulate = Color(random_color.x, random_color.y, random_color.z, 1.0)`
		`ship_texture.add_child(flame_texture)`
		`flame_texture.position.y = 11`
		
		`#Create the ship object from class defined above`
		`var new_ship = ShipData.new(flag_node, ship_node)`
		`ships.push_back(new_ship)`
	
	`#Create label`
	`var label = Label.new()`
	`add_child(label)`
	`label_node = label`
	`label_node.global_position = Vector2(-576.0, -324.0)`

`func reset_scene():`
	`#Reset the time, establish if in training or testing mode, and randomize all ships starting position`
	`time_left = max_time_per_trial`
	`ship_starting_pos = randNum.randf_range(-500.0, 500.0)`
	`current_mode = mode`
	
	`#If train mode, continue`
	`if current_mode == "train":`
		`#Run engine fast`
		`Engine.time_scale = engine_speed`
		`#Reset all ships and make visible`
		`for i in POPULATION_SIZE:`
			`ships[i].reset(ship_starting_pos)`
			`ships[i].shipNode.visible = true`
		`#Randomize flag position`
		`ShipData.flag.position.x = randNum.randf_range(-500.0, 500.0)`
	
	`#If teset mode, continue`
	`elif current_mode == "test":`
		`#Run at normal speed (x1.0)`
		`Engine.time_scale = 1.0`
		`#Reset all ships but only leave one visible`
		`for i in POPULATION_SIZE:`
			`ships[i].reset(ship_starting_pos)`
			`if i > 0:`
				`ships[i].shipNode.visible = false`
		`#Randomize flag position`
		`ShipData.flag.position.x = randNum.randf_range(-500.0, 500.0)`

`func _ready() -> void:`
	`randNum.randomize()`
	`create_environment()`
	`reset_scene()`
	`initialize_neat()`
	`initialize_window_properties()`

`func _physics_process(delta: float) -> void:`
	`var eng_speed = engine_speed`
	`var other_mode`
	`if mode == "test":`
		`eng_speed = 1.0`
		`other_mode = "train"`
	`else:`
		`other_mode = "test"`
	`label_node.text = "Engine speed: " + str(eng_speed) + "\nGen: " + str(gen) + "\n" + mode.capitalize() + " - Press Left Key to Switch to " + str(other_mode) + "\nPress Space to print best network data"`
	
	`#Switch mode`
	`if Input.is_action_just_pressed("ui_left"):`
		`if mode == "train" and best_ship_fitness >= 0.01: mode = "test"`
		`elif mode == "test": mode = "train"`
	
	`#Reduce time left by delta`
	`time_left -= delta`
	
	`#Run proper functinos (train or test)`
	`if current_mode == "train":`
		`train(delta)`
	`elif current_mode == "test":`
		`#Initialize NetworkAgent from the best genome`
		`test_ship.initialize_agent(best_ship_genome)`
		`test(delta)`
	
	`#Press space to print best genome contents`
	`if Input.is_action_just_pressed("ui_accept"):`
		`print("BEST GENOME CONTENTS:")`
		`print(best_ship_genome.get_genome_contents())`

`func train(delta):`
	`#At the start, all ships are active`
	`var ships_remaining = POPULATION_SIZE`
	
	`#Cycle through all ships`
	`for i in POPULATION_SIZE:`
		`#Keep track of ship in current iteration`
		`var current_ship = ships[i]`
		
		`#If our ship wasnt previously disabled (if its still running and in air), continue`
		`if current_ship.is_enabled():`
			`#Time out so kill the ship and apply rewards`
			`if time_left <= 0.0:`
				`current_ship.apply_reward(-35)`
				`current_ship.eliminate()`
				`var previous_fitness = neat.get_network_fitness(i)`
				`neat.set_network_fitness(i, previous_fitness + current_ship.get_fitness())`
				`pass`
			`#Hit wall so kill the ship and apply rewards`
			`if current_ship.did_hit_wall():`
				`current_ship.apply_reward(-50)`
				`current_ship.eliminate()`
				`var previous_fitness = neat.get_network_fitness(i)`
				`neat.set_network_fitness(i, previous_fitness + current_ship.get_fitness())`
				`pass`
			`#Hit ground so kill the ship and apply rewards`
			`if current_ship.did_hit_ground():`
				`#Rewarded for proximity to flag, soft landing, and upright landing`
				`var dist_to_flag = abs(current_ship.flag.global_position.x - current_ship.get_pos().x) / 576.0 #ship dist to flag from 0 (on flag) to 1 (on edge of screen)`
				`var proximity_reward = 100.0 - 250.0 * dist_to_flag`
				`var landing_velocity = clamp(current_ship.get_vel().length(), 0.0, 600.0) / 600.0`
				`var soft_landing_reward = (1.0 - landing_velocity) * 50.0`
				`var upright_amount = rad_to_deg(current_ship.get_rot())`
				`var upright_landing_reward = (1.0 - clamp(abs(upright_amount) / 70.0, 0.0, 1.0)) * 40.0`
				`current_ship.apply_reward(proximity_reward + soft_landing_reward + upright_landing_reward)`
				`current_ship.eliminate()`
				`var previous_fitness = neat.get_network_fitness(i)`
				`neat.set_network_fitness(i, previous_fitness + current_ship.get_fitness())`
				`pass`
			
			`#Passively reward for staying alive (delta is change in time so gets reward for time passing when enabled)`
			`current_ship.apply_reward(delta)`
			
			`#Passively punish for rotating too much (want to remain as upright as possible)`
			`var rot_deg = rad_to_deg(current_ship.get_rot())`
			`rot_deg = clamp(abs(rot_deg) / 70.0, 0.0, 1.0) #0 is no punishment, 70 degree angle is max punishment`
			`current_ship.apply_reward(-rot_deg / 4.0) #Max punishment is -0.25 reward each frame`
			
			`#Gets ships throttle and turn (outputs of network) based on state (inputs to network)`
			`var state = current_ship.get_state()`
			`var decision = neat.get_network_guess(i, state)`
			`var throttle = decision[0] / 2.0 + 0.5 #Range throttle from 0 to 1 instead of -1 to 1 because we dont want the ship applying force backwards`
			`var turn = decision[1]`
			`#Update the ship properties`
			`current_ship.update_ship(delta, throttle, turn)`
		
		`#If the ship isnt enabled, then decrease remaining ships by 1`
		`if !current_ship.is_enabled():`
			`ships_remaining -= 1`
	
	`#If no more remaining ships, continue`
	`if ships_remaining <= 0:`
		`#A trial has finished so increase counter`
		`current_trial += 1`
		`#Manage the best performing network`
		`var highest_fitness = 0.0`
		`var highest_index = -1`
		`for i in POPULATION_SIZE:`
			`var current_fit = ships[i].get_fitness()`
			`if current_fit > highest_fitness or highest_index == -1:`
				`highest_fitness = current_fit`
				`highest_index = i`
		
		`#If we ran through trials_per_gen amount of trials, go to the next gen`
		`if current_trial % trials_per_gen == 0:`
			`gen += 1`
			`current_trial = 0`
			
			`print("Gen ", gen, " highest: ", highest_fitness, " --- Global highest: ", best_ship_fitness)`
			
			`if highest_fitness > best_ship_fitness or gen % force_champ_reset == 0 or best_ship_fitness < 0.01:`
				`best_ship_fitness = highest_fitness`
				`print("NEW CHAMP!!!")`
				`best_ship_genome = neat.extract_pruned_network_data(highest_index)`
				`best_ship_genome.print()`
			
			`neat.next_generation()`
		
		`reset_scene()`

`func test(delta):`
	`#Grab the visible ship`
	`var current_ship = ships[0]`
	
	`if current_ship.is_enabled():`
		`#Kill the current ship if conditions below are met`
		`if time_left <= 0.0 or current_ship.did_hit_wall() or current_ship.did_hit_ground():`
			`current_ship.eliminate()`
			`pass`
		
		`#Gets ships throttle and turn (outputs of network) based on state (inputs to network)`
		`var decision = test_ship.guess(current_ship.get_state())`
		`var throttle = decision[0] / 2.0 + 0.5 #Range throttle from 0 to 1 instead of -1 to 1 because we dont want the ship applying force backwards`
		`var turn = decision[1]`
		`#Update the ship properties`
		`current_ship.update_ship(delta, throttle, turn)`
	
	`#Reset scene if one ship becomes disabled`
	`if !current_ship.is_enabled():`
		`reset_scene()`
