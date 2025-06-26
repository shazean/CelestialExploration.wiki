Welcome to the wiki on adding custom planets (using custom dimensions) that are compatible with Celestial Exploration. 

# Going to space from a pre-existing dimension:

This is the easiest step, requiring only a single json file.  

Your folder structure should look something like:

`data/YOURDATAPACKNAME/celestialexploration/dimensions`

Inside of that dimensions folder, create a new json file.  This should be the name of your dimension.

Your first line in the json file should be 

`”dimension”: “MODID:YOURDIMENSION”`

From here, you have two options.  If you’re planning to follow the rest of this tutorial and create a “planet” in space to represent your dimension, I recommend option A.  If you’re just wanting your dimension to be able to go to space without a way to return, follow option B.

## Option A: Space Coordinates

The default planets added by Celestial Exploration are laid out on a grid, the scale of which is configurable.  (See the Celestial Exploration common config.)  What we’re doing here is defining where on that grid our entrance into space should be.  The numbers defined here are multiplied by the scale of space (see config) to determine the chunk (not block) position.

Add lines to your json like so

	"space_chunk_coordinates": {
		"x": YOURVALUEHERE,
		"z": YOURVALUEHERE
	}

These should be whole numbers.  Negative values are allowed.

For reference (and to avoid using the same numbers), the default planets are added at these values:

	Sun: 0, 0
	Mercury: 1, 1
	Venus: 0, 2
	Earth: -2, 0
	Mars: 1, -3
	Jupiter: 6, 2
	Saturn: -2, 10
	Uranus: -15, -3
	Neptune: 6, -24

## Option B: Coordinate Scale

Rather than teleporting to a specific area in outer space, you can set a coordinate scale, and instead, your current location is multiplied by this coordinate scale to give your final location in outer space.  This is the same as what results in 1 block traveled in the Nether being equivalent to 8 blocks traveled in the Overworld.

(Note: what you set your coordinate scale to in your dimension file does not affect this, or vice versa, but it is exactly the same concept.)

Add the following line to your json file:

`"coordinate_scale": YOURVALUEHERE`

This value can be a decimal.  It must be greater than 0.

# Creating a new dimension for a planet

This is not exactly a tutorial on how to create custom datapack dimensions—this is specifically a tutorial on how to create dimensions for a planet for the mod Celestial Exploration.  I recommend seeking out a tutorial on how to create datapack dimensions in general if you want a more thorough understanding.

You will want three json files: dimension, dimension_type, and noise_settings (unless using a preset, see below).  Check out the [https://misode.github.io/worldgen/](https://misode.github.io/worldgen/) generator for assistance.

## Dimension:

For the dimension file, there are a few useful resources built into the mod, and that is biome presets.  The available presets are

	"minecraft:overworld"
	"minecraft:nether"
	"celestialexploration:desert_planet"
	"celestialexploration:icy_planet"
	"celestialexploration:forest_planet"
	"celestialexploration:ocean_planet"

These should be fairly self-explanatory.  The two vanilla ones will create biomes exactly the way the overworld and nether are, respectively.  The next few refer to some presets created specifically for datapacks to create different biome layouts using a combination of vanilla and some custom biomes.

To use a preset, your json should include:

	"biome_source": {
		"type": "minecraft:multi_noise",
		"preset": "MODID:PRESET"
	}

Additionally, if using one of the premade presets above, there are some complementary noise settings, respectively.  These are:

	"minecraft:overworld"
	"minecraft:nether"
	"celestialexploration:desert"
	"celestialexploration:icy"
	"celestialexploration:forest"
	"celestialexploration:ocean"

To use one of these, the following line should be in your json file:

`"settings": “MODID:NOISESETTINGS"`

You do not have to use a preset or the premade noise settings, and if you want to include custom biomes, you won’t be able to use a preset.  Again, seek out the misode generator linked above or a tutorial for creating datapack dimensions to help assist with this.

## Dimension type:

_(For versions 0.16.1 and later only)_

There’s two steps to creating custom sky effects for your dungeon.  This is entirely optional! If you skip this step, your sky will default to the Overworld sky.

First, create a new file under:

`data/YOURDATAPACKNAME/celestialexploration/dimension_effects`

The basic layout of this file is

	{
		"effects": "YOURDATAPACKNAME:EFFECTS_NAME",
		"sky": {
			"stars": "YOURVALUEHERE",
			"milkyway": "YOURVALUEHERE",
			"sun": {
				"texture": "MODID:SUN_TEXTURE",
				"size": YOURVALUEHERE
			},
			"ring_color": "YOURVALUEHERE",
			"moon_1": {
				"texture": "MODID:MOON_TEXTURE",
				"size": YOURVALUEHERE
			}
		},
		"weather": "YOURVALUEHERE",
		"cloud_level": YOURVALUEHERE
		"has_sunrise": false
		"has_ground": true,
		"force_bright_lightmap": false,
		"constantAmbientLight": false,
		"has_sunrise": false
	} 

Most of these values are optional, except the `“effects”` line.  If you don’t include this, your effects won’t work!

For stars and milkyway, your options are `“always”`, `“night”`, or `“none”`.  The default is `“none”`.  This should be self-explanatory.

For the sun, you have multiple options.  If you leave this blank or don’t include it, there will be no sun in the sky.  You can pass in any texture you like, including one you provide through your datapack, or other mods.  Some of the built-in options are `“minecraft:sun”`, `“celestialexploration:sun”`, and `“celestialexploration:sun_close_up”`.  Next, set the size.  The default size is `30.0`.

To include a binary star in the sky next to this first sun, you can include `“binary_star_texture”` and `“binary_star_size”`.  These work the same as above.

Next up, to include planetary rings in the sky, set a color.  This is looking for a hexcode in the format of `0xFFFFFF`.  If you do not want rings, do not include this line.

Next, you can include up to 4 moons, using the values `"moon_1"`, `"moon_2"`, `"moon_3"`, and `"moon_4"`.  This works the same as the sun, where you can pass in any texture, and set the size.  Default size is `18.0F`.

There are a number of built-in textures you can use, such as

	minecraft:moon_phases
	celestialexploration:callisto_phases
	celestialexploration:earth_phases
	celestialexploration:europa_phases
	celestialexploration:ganymede_phases
	celestialexploration:io_phases

`“weather”` can be set to `“rain_snow”`, `“dust_storms”`, or `“none”`.  The default is `“none”`.  `“rain_snow”` sets the weather to behave like the overworld—rain, snow, or no precipitation, as set according to the individual biome.  `“none”` will set the weather to have no precipitation at all, no matter what the biome is set to.  `“dust_storms”` sets dust storms to occur instead of rain or snow, regardless of a biome’s settings.

(Note: if a biome is set to be cold enough, even if the precipitation is set to none, snow will still spawn on the blocks.  To avoid this, be sure to add any custom biomes to the `celestialexploration:no_snow` biome tag.)

(Note 2: to add meteor showers to a biome, add the biome to the `celestialexploration:meteor_showers` biome tag.)

To set cloud level, add a number to `“cloud_level”`.  This can be 0 or negative numbers, but make sure you stay within the min and max Y levels set for your dimension!  To have no clouds at all, skip this line in your json, and it will default to no clouds.

Set `"has_sunrise"` to `"true"` for the sunrise to calculate the oranges and purples transition such as the Overworld has.  Set it to false for there to be no sunrise colors and the daytime sky color to fade directly into black.  Note that daytime sky colors are set per biome!

`“has_ground”`, `“force_bright_lightmap”`, and `“constantAmbientLight”` are more advanced things out of scope of this tutorial.

Lastly, for this to work, inside of your dimension_type json file, add the line

`"effects": "YOURDATAPACKNAME:EFFECTS_NAME"`

Make sure the effects name is identical to what you created in the previous json file!

# Creating a planet structure in space to teleport to a planet

Now that you have a dimension created, it’s time to create a structure to represent it and to setup teleportation to/from it via spaceship.

First, you will want to create a structure.  This is not a tutorial on how to create any structure via datapack, but specifically a tutorial on creating a planet structure.  There will be overlap, but I will gloss over some details.

First, create a json file under:

`worldgen/configured_structure_feature`

Name this after your planet.  This json file should look like

	{
		"type": "celestialexploration:planet",
		"config": {
			"start_pool": "YOURDATAPACKNAME:YOURPLANETSTARTPOOL",
			"size": 2,
			“x": YOURVALUEHERE,
			"z": YOURVALUEHERE
			},
		"biomes": "#celestialexploration:has_structure/space_structures",
		"adapt_noise": false,
		"spawn_overrides": {}
	}

It is very important that you do not modify the type and biomes sections!

Be sure to set the start_pool (this is a file we will create momentarily), and set the x and z values.  These should be the same values as what you set at the very beginning of this tutorial.  This determines exactly where in space your planet will generate.  Again, these are values to be multiplied by the space ratio (see config) to determine the chunk position of the planet.

Next, create a json file (same name) under:

`worldgen/structure_set`

This json file should look like

	{
		"structures": [
			{
			"structure": "YOURDATAPACK:YOURPLANET",
			"weight": 1
			}	
		],
		"placement": {
			"salt": 1,
			"spacing": 1,
			"separation": 0,
			"type": "minecraft:random_spread"
		}
	}

Once again, it is important to leave the spacing at 1 and the separation at 0! Set your structure.

Next, create a json file under

`worldgen/template_pool`

This is the start pool mentioned above, and should be the name defined there.  This is where we define what structure file is used.

There are a number of planet structures that you can use here.  These include:

	"celestialexploration:large_planet"
	"celestialexploration:medium_planet"
	"celestialexploration:small_planet"
	"celestialexploration:tiny_planet"
	"celestialexploration:ringed_planet"
 
(Note: technically, you can reference any existing structure nbt file, if you wanted to reference something from another loaded mod or a file you created yourself.)

Your json file should look something like:

	{
		"name": "YOURDATAPACK:YOURPLANET",
		"fallback": "minecraft:empty",
		"elements": [
			{
				"weight": 1,
				"element": {
					"location": “MODID:STRUCTUREFILE",
					"processors": "YOURDATAPACK:YOURPROCESSOR",
					"projection": "rigid",
					"element_type": "minecraft:single_pool_element"
				}
			}
		]
	}

If you are using a structure you created yourself, you may not want to use a processor, and you can replace that with `“minecraft:empty”`

Next, we’ll create the processor list mentioned above (if needed).  The processor list replaces some (or all) of the blocks in a structure with something else of your choosing.  This often can be used to add a little variety (i.e. randomly replacing bricks with cracked bricks), but in our case, we’ll be using it to change the existing structure to be made out of whatever blocks we want to represent our planet.

This file should be under:

`worldgen/processor_list`

Each planet structure is made out of 3 blocks: a single outer layer of white stained glass, several layers of stone, and a core of deepslate.  You can change all or none of these or anything in between, and you can change these to any block you like from any mod you have loaded.

(Note: The layer of white stained glass is so you can give your planet the effect of having an atmosphere/clouds, but if you do not want this, it can be changed to the same block you change the stone to be.)

	{
		"processors": [
			{
				"processor_type": "minecraft:rule",
				"rules": [
					{
						"input_predicate": {
							"block": "minecraft:stone",
							"predicate_type": "minecraft:block_match"
						},
						"location_predicate": {
							"predicate_type": "minecraft:always_true"
						},
						"output_state": {
							"Name": "MODID:NEWBLOCKHERE"
						}
					},
					{
						"input_predicate": {
							"block": "minecraft:deepslate",
							"predicate_type": "minecraft:block_match"
						},
						"location_predicate": {
							"predicate_type": "minecraft:always_true"
						},
						"output_state": {
							"Name": "MODID:NEWBLOCKHERE"
						}
					},
					{
						"input_predicate": {
							"block": "minecraft:white_stained_glass",
							"predicate_type": "minecraft:block_match"
						},
						"location_predicate": {
							"predicate_type": "minecraft:always_true"
						},
						"output_state": {
							"Name": "MODID:NEWBLOCKHERE"
						}
					}
				]
			}
		]
	}

And finally, we’ll create the file linking your dimension with this structure.

This final file should go under:

`data/YOURDATPACK/celestialexploration/planets`

Your file should look something like:

	{
		"target_dimension": "MODID:YOURDIMENSIONHERE",
		"spawn_chunk_coordinates": {
			"x": YOURVALUEHERE,
			"z": YOURVALUEHERE
			},
		"blocks": [
			"MODID:BLOCKONE",
			"MODID:BLOCKTWO",
			"MODID:BLOCKTHREE"
		]
	}

The values under spawn_chunk_coordinates should be exactly the same as what you set at the very beginning of this tutorial.

The list of blocks should also be exactly what you used in your processor list above, or the blocks your structure is made up of.

# Ta-Da!

If you've followed everything correctly, you should now have a structure that spawns in space that, when approached in the spaceship, teleports you to your custom dimension.