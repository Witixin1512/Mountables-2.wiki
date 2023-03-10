# Adding your own Mountable.

## The Theory

This is where Mountable registration is handled. Let's move deep into the `datapack` folder and move into `/data/mountables2/recipes`.

Each Mountable should have its own individual recipe `.json` file. The example companion block is present here and will be always registered if the `recipes` folder is empty. Otherwise, you can add your own Mountable json files here.

## Defining our Mountable.

Create a new `.json` file with a unique name your mountable will be using. For example, imagine you want your mountable to be called `purple_dragon`, you should create a file that's called `purple_dragon.json` and open it with any text editor.

After that, look at the example json shipped within the mod to see what you need to change for your Mountable.
```json
{
  "type" : "mountables2:custom_mountables",
  "unique_name" : "companion_block",
  "display_name" : "Companion",
  "hitbox" : [1.0, 1.0],
  "riding_position" : [0.0, -0.1, 0.0],
  "emissive_textures" : ["companion_block_emissive"],
  "canSwim": true,
  "canFly" : true,
  "canWalk": true,
  "attributes" : {
      "minecraft:generic.movement_speed" : 0.5,
      "minecraft:horse.jump_strength" : 0.5,
      "minecraft:generic.max_health" : 20,
      "minecraft:generic.flying_speed" : 0.5,
      "minecraft:generic.follow_range" : 20
  }
}
```