NOTE: This demo project was created using Godot 4.5

Watch it learn here: https://www.youtube.com/watch?v=NXMCGxy12ts

In a Godot project after the plugin has been imported, create a new scene. Attach a script to that root node (Node2D) and paste the script below into it. Run the program and watch NEAT learn to play Lunar Lander.

```GDScript
extends Node2D

#Ship, flame, amd flag image data
var ship_img_data = "iVBORw0KGgoAAAANSUhEUgAAABsAAAAlCAYAAACzpJKIAAAAAXNSR0IArs4c6QAAAERlWElmTU0AKgAAAAgAAYdpAAQAAAABAAAAGgAAAAAAA6ABAAMAAAABAAEAAKACAAQAAAABAAAAG6ADAAQAAAABAAAAJQAAAADoHlIeAAABH0lEQVRIDe2W0Q7DIAhF57L//2WnztuiIsi0Jlu6F9Qhh4tK6h72nydbHBmrQ4tzgnh/spw7th8DiTjkFAIExgmpA2aoGkt10EAAjwA1mKgIIFgNKMFMoBHgE047rKhsIgE2LrsYIP2rN55BE3trGV+9RKV31duDdfLYsZTsVmVbYd0yFvrJhJbIWmqTMgqK/HpOcmKHJhgbwbB4w1Kx6gtRz7WKmm+jFUAT+N8zazpzlv37XZ9TtkIV7kURn04SZOa2gQBL2lniABYYKwUB97EZmj5pLwUBG4Fb35nYQUjNkaBqpePowlBnNXrlEPZ1j4Ut47egzA3bce/KTFhY6bJu1sAmVSEzVl0Dg/cVtoAtUoU8WXXxz9g+rmohR+w3SLQ/Wdq6sFYAAAAASUVORK5CYII="
var flame_img_data = "iVBORw0KGgoAAAANSUhEUgAAAA0AAAAyCAYAAACHx1EEAAAAAXNSR0IArs4c6QAAAERlWElmTU0AKgAAAAgAAYdpAAQAAAABAAAAGgAAAAAAA6ABAAMAAAABAAEAAKACAAQAAAABAAAADaADAAQAAAABAAAAMgAAAACKuzf5AAAA3UlEQVRIDe2U0RXDIAhFNRt0hczQ/SfIDF2hI9g+5R0J4rHJ6Sd+RBFuHhBjSjGiA9GB6EB0YNmBrCJKOcTa1e6rrfOzzjV+U+6fl4S6ygSVLArchHooU3tIrrR7hAMp52w5KiGSKpwNDWhZDxnWdVZy8q+A2T9DfOVi/gMkX38QMvtQynJEhli7waPkp/duBy1xNrQPmSBrjhDzpwptRRJa1sV6wBJS71kvb0H6z4VEP4f715J6dGoIuqU0h5yuQQXDpoe9niIC1IUCJ8ZcqfkvPaGGS6ReJFfIKfABsjMn0f7pHIsAAAAASUVORK5CYII="
var flag_img_data = "iVBORw0KGgoAAAANSUhEUgAAAC0AAACQCAYAAACcTuIxAAAAAXNSR0IArs4c6QAAASBJREFUeJzt2tEOgyAQRFG28f9/2b41aMAsImMnueepaYqZrBsFSpS+vfN9XIyR+Lwd4A7L0Odb/WuJfW93R8RhyCutYllpy9Db6IC6aaL/hKn1Wigztnkdy0pbhh5uj1qyN5o/u9EbvyGWlbYMPdUeGaNtkGFZaUKrEFqF0CqWoYdfLvU8c8WLI8Oy0pahp+YeK1rlYqXMykVudmoa1YehFUqmDXosK20Z+smVS/O2XuyN3N5Ss6y0ZejlC9uyYGfVstKEViG0CqFVCK1CaBVCqxBahdAqhFYhtAqhVQitYhl6K3N/l5wOj2lYVtoydJTE+dLu4JfOnVpWmtAqhFY5PD0euJaEZaUtQwMAAAAAAAAAAAAAAAAAAAAAAAD/4AswPRmizIlIsAAAAABJRU5ErkJggg=="

#NEAT objects
var randNum = RandomNumberGenerator.new()
var config = NEATConfig.new()
var neat = NEATAgent.new()
var best_ship_genome = GenomeData.new()
var test_ship = NetworkAgent.new()

#NEAT Parameters
const INPUTS: int = 7
const OUTPUTS: int = 2
const POPULATION_SIZE: int = 125 #Cannot be < 50
const SPECIES_COUNT: int = 12 #Must be >= 5 and < (POPULATION_SIZE / 10)
const INITIAL_CONNECTIONS: float = 0.8
const MAX_MEMORY_FRAMES: int = 200

#Mutation rates
const WEIGHT_MUTATION_CHANCE: float = 0.85
const CONNECTION_MUTATION_CHANCE: float = 0.04
const TOGGLE_MUTATION_CHANCE: float = 0.02
const NEURON_MUTATION_CHANCE: float = 0.01
const LEAK_MUTATION_CHANCE: float = 0.02

#Topology Caps
const CONNECTION_CAP: int = 22
const NEURON_CAP: int = 14

#Environmental constants
const GRAVITY: float = 40.0
const ENGINE_ACCEL: float = 50.0
const TORQUE_ACCEL: float = 2.0

const TRAIN_SPEED: float = 15.0
const MAX_TIME_PER_TRIAL: float = 7.0
const TRIALS_PER_GEN: int = 6 #Ships must land consistently to prevent lucky one-off scores (average of many lands shows true score)
const GENS_FORCE_CHAMP_RESET: int = 50 #Sometimes a ship will get lucky (maybe from lucky flag placement). This forces a new champ every X gens.

#Other simulation variables
var mode: String = "train"
var current_mode: String
var gen: int = 0
var current_trial: int = 0
var time_left: float
var ship_starting_pos: float
var ships: Array = []
var label_node: Label
var best_ship_fitness: float = 0.0
var eng_speed: float = 1.0
var last_time: float

#Ship class (handles data for individual ship)
class ShipData:
	static var flag: Node2D
	var shipNode: Node2D
	
	#Ship state variables
	var pos: Vector2 = Vector2(0.0, -220.0)
	var rot: float = 0.0
	var vel: Vector2 = Vector2.ZERO
	
	#Network state
	var enabled: bool = true
	var accumulated_fitness: float = 100.0 #Initial base fitness (allows us to subtract from a score without going into negative)
	
	func _init(flag_node: Node2D, ship_node: Node2D) -> void:
		flag = flag_node
		shipNode = ship_node
	
	func reset(starting_pos: float) -> void:
		pos = Vector2(starting_pos, -220.0)
		rot = 0.0
		vel = Vector2.ZERO
		enabled = true
		accumulated_fitness = 100.0
	
	func update_ship(throttle: float, turn: float, delta: float) -> void:
		#Make the flame appear larger depending on throttle value
		shipNode.get_child(0).get_child(0).scale = Vector2.ONE * pow(throttle, 2)
		
		#Ship physics
		vel.y += GRAVITY
		var thrust_dir = Vector2.UP.rotated(rot)
		vel += thrust_dir * throttle * ENGINE_ACCEL
		rot += turn * TORQUE_ACCEL * delta
		pos += vel * delta
		
		#Apply visuals to node
		shipNode.position = pos
		shipNode.rotation = rot
	
	func get_state() -> PackedFloat32Array:
		#Normalizes inputs to be between -1.0 and 1.0 for the neural network
		var dist_to_flag = flag.global_position - pos
		return PackedFloat32Array([
			#Distance to wall
			clamp(pos.x / 576.0, -1.0, 1.0),
			clamp(pos.y / 324.0, -1.0, 1.0),
			#Distance to flag
			clamp(dist_to_flag.x / 1152.0, -1.0, 1.0),
			clamp(dist_to_flag.y / 648.0, -1.0, 1.0),
			#Velocity
			clamp(vel.x / 450.0, -1.0, 1.0),
			clamp(vel.y / 450.0, -1.0, 1.0),
			#Rotation
			clamp(rad_to_deg(rot) / 90.0, -1.0, 1.0)
		])
	
	func apply_reward(score_delta: float) -> void:
		accumulated_fitness += score_delta
	
	#Collision checks
	func did_hit_wall() -> bool: return pos.y < -304.0 or pos.x < -546.0 or pos.x > 546.0
	func did_hit_ground() -> bool: return pos.y > 304.0
	func eliminate() -> void: enabled = false
	
	#Getters
	func get_fitness() -> float: return max(0.01, accumulated_fitness)
	func get_pos() -> Vector2: return pos
	func get_vel() -> Vector2: return vel
	func get_rot() -> float: return rot
	func is_enabled() -> bool: return enabled

#Initialization functions
func _ready() -> void:
	randNum.randomize()
	create_environment()
	reset_scene()
	initialize_neat()
	initialize_window_properties()

func initialize_window_properties() -> void:
	RenderingServer.set_default_clear_color(Color.BLACK)
	var window = get_window()
	var resolution = Vector2i(1152, 648)
	
	window.content_scale_size = resolution
	window.size = resolution
	window.move_to_center()
	window.content_scale_mode = Window.CONTENT_SCALE_MODE_CANVAS_ITEMS
	
	change_speed(TRAIN_SPEED)
	DisplayServer.window_set_vsync_mode(DisplayServer.VSYNC_DISABLED)
	get_viewport().canvas_item_default_texture_filter = Viewport.DEFAULT_CANVAS_ITEM_TEXTURE_FILTER_NEAREST

func initialize_neat() -> void:
	config.initialize(INPUTS, OUTPUTS, POPULATION_SIZE, SPECIES_COUNT, INITIAL_CONNECTIONS, MAX_MEMORY_FRAMES, WEIGHT_MUTATION_CHANCE, CONNECTION_MUTATION_CHANCE, TOGGLE_MUTATION_CHANCE, NEURON_MUTATION_CHANCE, LEAK_MUTATION_CHANCE, CONNECTION_CAP, NEURON_CAP)
	
	#Initialize a new population
	neat.initialize_population(config)
	
	#Initialize a population from a previously trained network (comment the initialize_population function above if importing instead)
	#var import_data = [8, 2, 200, [1, 10, -0.55513173341751, 13.0345277786255, 4.33606100082397], [1, 11, 0.04438260197639, 13.0345277786255, 1.96329581737518], [2, 8, -0.72602152824402, 4.91134262084961, 3.82237982749939], [2, 9, 1.32466447353363, 4.91134262084961, 1.16543114185333], [3, 8, -0.98600721359253, 8.24328327178955, 3.82237982749939], [3, 12, -0.4719603061676, 8.24328327178955, 13.171537399292], [3, 11, -0.99646759033203, 8.24328327178955, 1.96329581737518], [4, 8, 0.34761983156204, 4.37600612640381, 3.82237982749939], [4, 9, -0.71053582429886, 4.37600612640381, 1.16543114185333], [5, 8, 1.72303628921509, 7.9944429397583, 3.82237982749939], [5, 9, -0.05830373615026, 7.9944429397583, 1.16543114185333], [5, 12, -0.10181517899036, 7.9944429397583, 13.171537399292], [6, 8, 0.16447421908379, 4.38318872451782, 3.82237982749939], [6, 9, -2.04158234596252, 4.38318872451782, 1.16543114185333], [7, 8, 0.64269423484802, 4.50900554656982, 3.82237982749939], [7, 12, 0.19304879009724, 4.50900554656982, 13.171537399292], [10, 8, -0.17406439781189, 4.33606100082397, 3.82237982749939], [12, 8, -0.20479075610638, 13.171537399292, 3.82237982749939], [11, 9, -0.02753337845206, 1.96329581737518, 1.16543114185333]]
	#var importGenome = GenomeData.new()
	#importGenome.initialize(import_data)
	#neat.import_template(importGenome, config)

func img_data_to_texture(img_data: String) -> ImageTexture:
	var buffer = Marshalls.base64_to_raw(img_data)
	var img = Image.new()
	img.load_png_from_buffer(buffer)
	return ImageTexture.create_from_image(img)

func create_environment() -> void:
	var camera = Camera2D.new()
	add_child(camera)
	camera.enabled = true
	
	#Create stars in background
	var stars = GPUParticles2D.new()
	stars.amount = 400
	stars.lifetime = 10.0
	var particles = ParticleProcessMaterial.new()
	particles.emission_shape = ParticleProcessMaterial.EMISSION_SHAPE_BOX
	particles.emission_box_extents = Vector3(572.0, 324.0, 1.0)
	particles.gravity = Vector3.ZERO
	
	var scale_curve = CurveTexture.new()
	var curve = Curve.new()
	curve.add_point(Vector2(0.0, 0.0))
	curve.add_point(Vector2(0.5, 1.0))
	curve.add_point(Vector2(1.0, 0.0))
	scale_curve.curve = curve
	particles.scale_curve = scale_curve
	stars.process_material = particles
	add_child(stars)
	
	#Creating flag node up here but adding flag to scene tree below because i want flag to be in front of ship when overlapping but flag_node must be passed into the ship initialization
	var flag_node = Sprite2D.new()
	
	#Create and initialize ships
	var ship_manager_node = Node2D.new()
	add_child(ship_manager_node)
	for i in POPULATION_SIZE:
		var ship_node = Node2D.new()
		ship_manager_node.add_child(ship_node)
		
		var ship_texture = Sprite2D.new()
		ship_texture.texture = img_data_to_texture(ship_img_data)
		var random_color = Vector3(randf_range(0.1, 1.0), randf_range(0.1, 1.0), randf_range(0.1, 1.0)).normalized()
		ship_texture.self_modulate = Color(random_color.x, random_color.y, random_color.z, 1.0)
		
		var flame_texture = Sprite2D.new()
		flame_texture.texture = img_data_to_texture(flame_img_data)
		flame_texture.position.y = 11
		
		ship_node.add_child(ship_texture)
		ship_texture.add_child(flame_texture)
		
		var new_ship = ShipData.new(flag_node, ship_node)
		ships.push_back(new_ship)
	
	#Create flag
	flag_node.texture = img_data_to_texture(flag_img_data)
	add_child(flag_node)
	flag_node.position.y = 324.0
	
	#Create Label for displaying mode (train or test)
	label_node = Label.new()
	add_child(label_node)
	label_node.global_position = Vector2(-576.0, -324.0)

func reset_scene() -> void:
	time_left = MAX_TIME_PER_TRIAL
	ship_starting_pos = randNum.randf_range(-500.0, 500.0)
	current_mode = mode
	
	ShipData.flag.position.x = randNum.randf_range(-500.0, 500.0)
	
	if current_mode == "train":
		change_speed(TRAIN_SPEED)
		for i in POPULATION_SIZE:
			ships[i].reset(ship_starting_pos)
			ships[i].shipNode.visible = true
	
	elif current_mode == "test":
		change_speed(1.0)
		for i in POPULATION_SIZE:
			ships[i].reset(ship_starting_pos)
			#Make only the first ship visible for testing
			ships[i].shipNode.visible = (i == 0)

func _physics_process(delta: float) -> void:
	label_node.text = mode
	
	if Input.is_action_just_pressed("ui_left"):
		if mode == "train" and best_ship_fitness >= 0.01:
			mode = "test"
		elif mode == "test":
			mode = "train"
	
	if Input.is_action_just_pressed("ui_accept"):
		print(best_ship_genome.get_genome_contents())
		best_ship_genome.print()
	
	time_left -= delta
	
	if current_mode == "train":
		train(delta)
	elif current_mode == "test":
		test(delta)

func train(delta: float) -> void:
	var ships_remaining = POPULATION_SIZE
	
	#Run through all ships
	for i in POPULATION_SIZE:
		var current_ship = ships[i]
		
		if current_ship.is_enabled():
			#Check if the ship's run is over and calculate reward if so
			if time_left <= 0.0:
				current_ship.apply_reward(-35)
				current_ship.eliminate()
			elif current_ship.did_hit_wall():
				current_ship.apply_reward(-50)
				current_ship.eliminate()
			elif current_ship.did_hit_ground():
				#Landing rewards (distance to flag, soft landing, upright)
				var dist_to_flag = abs(current_ship.flag.global_position.x - current_ship.get_pos().x) / 576.0
				var proximity_reward = 100.0 - 250.0 * dist_to_flag
				var landing_velocity = clamp(current_ship.get_vel().length(), 0.0, 600.0) / 600.0
				var soft_landing_reward = (1.0 - landing_velocity) * 70.0
				var upright_amount = rad_to_deg(current_ship.get_rot())
				var upright_landing_reward = (1.0 - clamp(abs(upright_amount) / 70.0, 0.0, 1.0)) * 70.0
				
				current_ship.apply_reward(proximity_reward + soft_landing_reward + upright_landing_reward)
				current_ship.eliminate()
			
			#Add the fitness to the network in NEAT
			if !current_ship.is_enabled():
				var previous_fitness = neat.get_network_fitness(i)
				neat.set_network_fitness(i, previous_fitness + current_ship.get_fitness())
				continue
			
			#Passively reward survival and punish extreme rotation
			current_ship.apply_reward(delta)
			var rot_deg = clamp(abs(rad_to_deg(current_ship.get_rot())) / 70.0, 0.0, 1.0)
			current_ship.apply_reward(-rot_deg * delta / 4.0)
			
			#Grab the guess from the NEAT network based on state and update the ship
			var state = current_ship.get_state()
			var decision = neat.get_network_guess(i, state)
			var throttle = decision[0] / 2.0 + 0.5 #Range from 0 to 1 instead of -1 to 1 (because of tanh output function)
			var turn = decision[1]
			
			current_ship.update_ship(throttle, turn, delta)
		
		#Track living ships
		if !current_ship.is_enabled():
			ships_remaining -= 1
	
	#If there are no ships remaining in the current trial, continue
	if ships_remaining <= 0:
		current_trial += 1
		
		for i in POPULATION_SIZE:
			neat.clear_network_memory(i)
		
		#If enough trials have passed, breed next generation
		if current_trial % TRIALS_PER_GEN == 0:
			gen += 1
			current_trial = 0
			var highest_fitness = 0.0
			var highest_index = -1
			
			#Evaluate final fitness and apply size penalties to keep the network at a minimum size
			for i in POPULATION_SIZE:
				var avg_fit = neat.get_network_fitness(i) / TRIALS_PER_GEN
				var penalty = (neat.get_network_connection_amount(i) * 0.2) + (neat.get_network_neuron_amount(i) * 0.33)
				var final_fit = max(0.02, avg_fit - penalty)
				
				neat.set_network_fitness(i, final_fit)
				
				if final_fit > highest_fitness or highest_index == -1:
					highest_fitness = final_fit
					highest_index = i
			
			#Update the global champ
			if highest_fitness > best_ship_fitness or gen % GENS_FORCE_CHAMP_RESET == 0 or best_ship_fitness < 0.01:
				if gen % GENS_FORCE_CHAMP_RESET == 0:
					print("Forcing Champion Reset.")
					print(best_ship_genome.get_genome_contents())
				
				best_ship_fitness = highest_fitness
				
				# Extract pruned data and assign to testing agent
				var raw_genome_array = neat.extract_pruned_network_data(highest_index).get_genome_contents()
				best_ship_genome = GenomeData.new()
				best_ship_genome.initialize(raw_genome_array)
				test_ship.initialize_agent(best_ship_genome)
			
			if gen > 1: print("Time of last gen: ", Time.get_unix_time_from_system() - last_time)
			last_time = Time.get_unix_time_from_system()
			print("Gen ", gen, " highest: ", highest_fitness, " --- Global highest: ", best_ship_fitness)
			
			#Get the next generation based on fitness evaluations
			neat.next_generation()
		
		#Start the next trial
		reset_scene()

func test(delta: float) -> void:
	var current_ship = ships[0]
	
	if current_ship.is_enabled():
		if time_left <= 0.0 or current_ship.did_hit_wall() or current_ship.did_hit_ground():
			current_ship.eliminate()
		else:
			var decision = test_ship.guess(current_ship.get_state())
			var throttle = decision[0] / 2.0 + 0.5
			var turn = decision[1]
			current_ship.update_ship(throttle, turn, delta)
	
	if !current_ship.is_enabled():
		test_ship.clear_memory()
		reset_scene()

func change_speed(multi: float) -> void:
	#Allow engine to speed up for training and slow down for testing
	eng_speed = multi
	Engine.time_scale = multi
	Engine.physics_ticks_per_second = int(60 * multi)
	Engine.max_physics_steps_per_frame = int(multi + 10.0)
```
