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

Let's dissect this slowly okay?
The first `{}` are part of how JSON files are defined. These are always required. The first line, the one that starts with `type:` is required for the Mod to be able to read our files as recipes. Otherwise it will either throw an error or straight up ignore the file.

### Naming our Mountable

```json
"unique_name" : "companion_block",
"display_name" : "Companion"
```

These fields tell the mod about how our Mountable should be named. The first one affects how we should be naming our model files and how it's going to be stored. It should be unique, as the name implies, and should be lowercased and without spaces. The display name field gives the Mountable a name to tell them apart.

For our example, we might be filling these fields with `purple_dragon` and `Purple Dragon`, or if we want it to display something more unique than that, then that works too.

### Positioning our Mountable

```json
"hitbox" : [1.0, 1.0],
"riding_position" : [0.0, -0.1, 0.0]
```

These two fields affect the hitbox of the model (keep in mind that Minecraft Pathfinding does not play very well with big hitboxes), and the distance that the player is offset by when riding it. The hitbox is a pair of width, height while the riding position takes xyz parameters. The values are highly dependant on your Model.

### Adding emissive layers

```json
"emissive_textures" : ["companion_block_emissive"]
```

This is a field that allows you to add an Emissive Layer which is switchable using the Command Chip item. The default mountable uses it to have the buttons of the Companion Block glow. If you don't need it or don't want it, keep the array empty.

### Mountable Abilities

```json
"canSwim": true,
"canFly" : true,
"canWalk": true
```

These three boolean values allow you to configure the abilities of the Mountable before the game has even started. This is useful if you want to make a Mountable that can only fly, walk, or swim. It will still be able to survive and move minimally in other environments, but it might feel better.

Setting any field to false with remove it from the Companion Chip AI Screen.

### Mountable Attributes

```json
  "attributes" : {
      "minecraft:generic.movement_speed" : 0.5,
      "minecraft:horse.jump_strength" : 0.5,
      "minecraft:generic.max_health" : 20,
      "minecraft:generic.flying_speed" : 0.5,
      "minecraft:generic.follow_range" : 20
  }
```

The `attributes` field is used to give the Mountable specific values of Vanilla and non Vanilla Attributes. You can tweak the max health, speed, or follow range of the Mountable here. Attributes must be namespaced, aka prefixed, with the modid they come from. Vanilla attributes can be found [here](https://minecraft.fandom.com/wiki/Attribute).

### Hypothetical example

Our `purple_dragon.json` might look like this:
```json
{
  "type" : "mountables2:custom_mountables",
  "unique_name" : "purple_dragon",
  "display_name" : "Amethyst",
  "hitbox" : [2.0, 1.5],
  "riding_position" : [0.0, -0.1, 0.0],
  "emissive_textures" : [],
  "canSwim": false,
  "canFly" : true,
  "canWalk": true,
  "attributes" : {
      "minecraft:generic.movement_speed" : 0.5,
      "minecraft:horse.jump_strength" : 0.2,
      "minecraft:generic.max_health" : 200,
      "minecraft:generic.flying_speed" : 0.7,
      "minecraft:generic.follow_range" : 40
  }
}
```

Now, it's time to go make our small resourcepack!
